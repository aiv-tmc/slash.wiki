# Slash Protocol — Developer Guide

**Protocol version:** `0.5.0`

## What is Slash?

Slash is a standalone Layer-1 blockchain that uses a **Paged Multi-Input State (PMIS)** instead of a traditional UTXO or account model. It offers:

* **1 billion cells** as the atomic unit of value.
* **RandomX proof-of-work** consensus (CPU-friendly, ASIC-resistant) funded by a halving emission schedule plus a perpetual one-cell-per-block slot tail.
* **Adaptive governance** via BIP-9 style version bits with per-retarget-window signal counting.
* **On-chain DAO**: proposals and votes ride transaction memos; voting weight is snapshot-pinned locked supply; treasury movements execute only through passed proposals.
* **Dev fund**: a basis-point share of every user transfer and of every coinbase subsidy, activated by soft fork and adjustable by the DAO.
* **Native onion routing** for transaction privacy with challenge-attested relay keys.
* **Per-page Merkle trees** enabling compact light-client proofs.
* **Atomic cross-page transactions** with speculative execution and rollback.
* **A cell-denominated bonding-curve treasury** with atomic buy/sell settlement.

This guide describes every data structure, wire format, and API surface needed to build a wallet, explorer, or exchange integration.

---

## Core Concepts: PMIS

### The Ledger is Cells
The global ledger consists of exactly **1,000,000,000 cells**, indexed `0` through `999,999,999`. A cell is the smallest indivisible unit of value. There are no "coins" or "accounts" in the traditional sense — only ownership over contiguous ranges of cells.

### Pages
Cells are partitioned into **pages** of **65,536 cells** each, yielding **15,259 pages** total. Page IDs are `0` through `15,258`.

| Page ID | Global Cell Range |
|---------|-------------------|
| 0 | `0 – 65,535` |
| 1 | `65,536 – 131,071` |
| ... | ... |
| 15,258 | `999,948,288 – 999,999,999` |

The last page is smaller because 1,000,000,000 is not a multiple of 65,536 (it holds 51,712 cells).

### Clean vs. Dirty Pages
* **Clean (pristine)** — a page that has never been modified. It is implicitly owned entirely by the **Treasury** (`[0u8; 32]`).
* **Dirty** — a page that has been mined or transferred. Dirty pages are stored in a sparse map and persisted to disk.

When a dirty page returns to a single range fully owned by the Treasury, it is **evicted** from memory and disk automatically. The pristine commitment equals the materialized commitment, so eviction loses no information.

### Ranges
Inside a page, ownership is tracked as a sorted map of **ranges**. Each range is:

```text
(start_offset, end_offset_exclusive, owner_32_bytes)
```

Ranges are non-overlapping, gapless, and eagerly merged when adjacent owners match.

### Special Addresses
| Address (hex) | Name | Purpose |
|---------------|------|---------|
| `0000...0000` | **Treasury** | Owns all unissued cells. Mints the coinbase subsidy and treasury-sale cells. |
| `0101...0101` | **Fee Vault** | Collects mandatory transaction fees. Miners claim from this address without a signature. |
| `0202...0202` | **Treasury Vault** | Collects payments for treasury purchases. Funds sell payouts. |
| `0303...0303` | **Dev Fund** | Collects the dev-fund share of transfers and coinbase. Spends require the dev fund signer key, at most one per block. |

---

## Cryptographic Primitives

### Ed25519
* **Purpose:** transaction signing, treasury and dev fund signer operations, peer identity, onion-key attestation.
* **Key format:** 32-byte secret seed, 32-byte public key.
* **Signature format:** 64 bytes.

### X25519
* **Purpose:** onion-routing key exchange.
* **Key format:** 32-byte static secret, 32-byte public key.
* **Usage:** ephemeral-static ECDH to derive AES keys per hop.

### AES-256-GCM
* **Purpose:** encrypt onion layers and wallet files.
* **Nonce:** 12 bytes, random per encryption.
* **Key:** 32 bytes, derived via X25519 shared secret or Argon2id.

### Blake3
* **Purpose:** general-purpose hashing.
* **Used for:** transaction signature hashes, block hashes, body hashes, Merkle tree nodes, transaction IDs.

### Argon2id
* **Purpose:** password-based key derivation for wallet encryption.
* **Parameters:** default Argon2id (3 iterations, 64 MB memory, 4 lanes).

### VRF (ECVRF-EDWARDS25519-SHA512-TAI)
* **Purpose:** treasury cell selection and verifiable randomness.
* **Suite:** EDWARDS25519 point encoding, SHA-512 digest, Try-And-Increment candidate generation per RFC 9381.
* **Proof size:** 80 bytes (compressed gamma point 32 + challenge scalar 16 + response scalar 32).
* **Output size:** 32 bytes.
* **Vectors:** the official RFC 9381 test vectors reproduce byte for byte in the implementation test suite.

---

## Accounts, Addresses, and Keys

### Address Format
An address is the **32-byte Ed25519 public key**, encoded as **64 lowercase hex characters**. There is no checksum built into the address; validation relies on signature verification.

### Key Generation (Pseudo-code)
```text
secret = random(32 bytes)
public = ed25519_public_key_from_secret(secret)
address = hex_encode(public)
```

### Wallet Encryption
Wallet files are encrypted with AES-256-GCM using a key derived from the user's password via Argon2id. On-disk format (bincode serialized):

```text
salt:       [u8; 16]
nonce:      [u8; 12]
ciphertext: Vec<u8>
```

---

## Transactions

### Transaction Structure

| Field | Type | Description |
|-------|------|-------------|
| `from` | `[u8; 32]` | Sender's Ed25519 public key, or TREASURY for treasury transactions. |
| `inputs` | `Vec<(u64, u64)>` | Global cell ranges to spend, end exclusive. |
| `outputs` | `Vec<Output>` | Output ranges, exactly packing the inputs in declaration order. |
| `sig` | `Vec<u8>` | 64-byte Ed25519 signature. Empty for the coinbase and for transactions whose validity comes from pairing or block-level rules. |
| `scheme` | `u8` | Signature scheme: 0 = Ed25519, 1 = reserved post-quantum (soft-fork gated). |
| `memo` | `Option<Vec<u8>>` | Optional payload: DAO operations while `dao_v1` is active. Committed into the signature hash. |

#### Output Structure
| Field | Type | Description |
|-------|------|-------------|
| `start` | `u64` | Global start cell index. |
| `end` | `u64` | Global end cell index (exclusive). |
| `to` | `[u8; 32]` | Recipient address. |
| `lock` | `Option<u64>` | If `Some(H)`, cells are locked until height `H`. |

### Transaction Validation Rules
For a transaction to be valid, **all** of the following must hold:

1. **Non-empty inputs.**
2. **Conservation of cells** — `sum(inputs) == sum(outputs)`.
3. **Minimum output** — `total_out >= 50` cells.
4. **Known scheme** — 0, or 1 only while the `scheme1_ready` rule is active.
5. **Signature** — valid Ed25519 over the transaction hash; treasury transactions verify against the treasury signer key, dev fund spends against the dev fund signer key. While `dao_v1` is active, signer-authorized treasury transactions are rejected outright.
6. **Ownership** — every input cell is owned by `from` at the executing height.
7. **Locks** — no input cell is locked beyond the current height.
8. **Output packing** — outputs exactly pack the inputs in declaration order, no gaps.
9. **Per-page balance** — each affected page balances independently.
10. **Minimum fee** — fee-vault output satisfies `fee * 200 >= total_out` (0.5%).
11. **Dev-fund share** — while `dev_fund` is active and `dev_fee_bps > 0`, the dev-fund output satisfies `dev >= max(total_out * dev_fee_bps / 10000, 1)`; dev fund spends are exempt.
12. **Treasury pairing** — a signed treasury mint/payout at index `i > 0` requires a matching payment earlier in the same block (see Treasury).

### Transaction Signature Hash
Blake3 over the concatenation of:

```text
from (32)
|| for each input: start (le u64), end (le u64)
|| for each output: start (le u64), end (le u64), to (32), lock (le u64) if present
|| chain_id (UTF-8, e.g. "/slash/0.5.0")
|| scheme (1 byte)
|| memo: 0x00 for None, or 0x01 || len (le u64) || bytes
```

The chain identifier prevents replay across networks; the memo commitment prevents re-purposing a signed transaction as a governance operation.

### Transaction ID
```text
txid = blake3(sig)
```

### Fee Model
Every non-coinbase, non-treasury, non-dev-fund-spend transaction pays at least `total_out / 200` cells (0.5%) into the fee vault. Miners claim accumulated fees through the block's `fee_claims`, sweeping only unlocked vault cells in canonical order.

### Governance Payloads (memo)
While `dao_v1` is active, a transaction memo may carry a bincode-serialized `DaoOp`:

```text
DaoOp::SubmitProposal { payload: DaoPayload }
DaoOp::Vote { proposal_id: u64, approve: bool }
```

`DaoPayload` variants: `TreasuryMint { amount, to }`, `TreasuryPayout { amount, to }`, `RotateDevFundSigner { public }`, `RotateTreasurySigner { public }`, `SetDevFee { bps }`, `SetMineFee { bps }`.

The operation applies only after the carrying transfer succeeds. Voting weight is the voter's locked supply at the proposal snapshot height: cells locked to at least `snapshot + 10,000`. One address casts at most one vote per proposal; the first vote wins. A proposal closes at `start + 4032` blocks; passing requires a quorum of 5% of the snapshot locked supply and a strict majority of cast weight. Passed proposals execute at `end + 1008` through the canonical treasury selection.

---

## Blocks and Consensus

### Block Structure

| Field | Type | Description |
|-------|------|-------------|
| `version` | `u32` | Block version; soft forks may require `>= 2`. |
| `prev` | `[u8; 32]` | Blake3 hash of the previous block header. |
| `time` | `u64` | Unix timestamp, seconds. |
| `height` | `u64` | Absolute height (genesis = 0). |
| `nonce` | `u64` | RandomX nonce. |
| `miner` | `[u8; 32]` | Miner address. |
| `mined_cell` | `u64` | The single treasury-owned cell claimed as the PoW slot reward. |
| `txs` | `Vec<Tx>` | Up to 1,000 transactions. `txs[0]` is the coinbase while the subsidy is positive. |
| `fee_claims` | `Vec<Output>` | Unlocked fee-vault ranges claimed by the miner. |
| `difficulty` | `u64` | Difficulty target. |
| `page_roots` | `BTreeMap<u16, [u8; 32]>` | Merkle root of every dirty page after executing this block. |

### Coinbase Rules (eras 0–8)
* `txs[0]` exists, `from == TREASURY`, `sig` empty.
* All outputs go to `block.miner`, plus the exact dev-fund share `subsidy * mine_fee_bps / 10000` to DEV_FUND while `dev_fund` is active.
* Sum of outputs equals `subsidy_at(height)` exactly.
* Inputs are the canonical `select_single(TREASURY, subsidy)` range.
* No other unsigned treasury transaction may appear.
* From era 9 onward the subsidy is zero, the coinbase is omitted, and `txs` may be empty.

### Block Header (Light)
All fields of `Block` except `txs` and `fee_claims`. Used for header-first sync.

### Block Hash
Blake3 over `version || prev || time || height || nonce || miner || mined_cell || difficulty || body_hash`, where `body_hash` commits to every transaction (including memos) and fee claim.

### Proof-of-Work (RandomX)
```text
input = prev (32) || time (le u64) || height (le u64) || nonce (le u64) || miner (32)
value = first 8 bytes of RandomX(input), little-endian
valid iff value % difficulty == 0
PoW slot = value % 1_000_000_000
```
The slot cell must be treasury-owned in the parent state and must not collide with coinbase inputs. A difficulty of zero never validates.

### Emission Schedule
```text
subsidy_at(height):
    era = height / 420_480
    era >= 9 ? 0 : 500 >> era
```

| Era | Heights | Subsidy/block | Era supply | Cumulative |
|---|---|---|---|---|
| 0 | 0 – 420,479 | 500 | 210,240,000 | 210,240,000 |
| 1 | 420,480 – 840,959 | 250 | 105,120,000 | 315,360,000 |
| 2 | 840,960 – 1,261,439 | 125 | 52,560,000 | 367,920,000 |
| 3 | 1,261,440 – 1,681,919 | 62 | 26,069,760 | 393,989,760 |
| 4 | 1,681,920 – 2,102,399 | 31 | 13,034,880 | 407,024,640 |
| 5 | 2,102,400 – 2,522,879 | 15 | 6,307,200 | 413,331,840 |
| 6 | 2,522,880 – 2,943,359 | 7 | 2,943,360 | 416,275,200 |
| 7 | 2,943,360 – 3,363,839 | 3 | 1,261,440 | 417,536,640 |
| 8 | 3,363,840 – 3,784,319 | 1 | 420,480 | 417,957,120 |
| 9+ | from 3,784,320 | 0 | 0 | **417,957,120 (~41.8 % of N)** |

From era 9 the coinbase subsidy is zero; security is funded by transaction fees plus the **perpetual PoW slot tail**: exactly one treasury-owned cell minted to the miner per block at every height, forever (~105,120 cells per year, roughly 0.0105% of the unissued supply annually). The tail preserves the conservation invariant because the cell is debited from the treasury balance entry; at one cell per 300-second block the treasury depletion horizon is on the order of 5,500 years.

### Difficulty Adjustment
* **Interval:** every 2,016 blocks.
* **Target spacing:** 300 seconds.
* **Formula:** `new_diff = old_diff * (2016 * 300) / actual_time`.
* **Clamp:** 4× up or down per interval; minimum difficulty 1.

### Time Rules
* `time` must be greater than the median timestamp of the last 11 blocks.
* `time` must not exceed `now + 2 hours`. Node operators must run NTP: the consensus clock tolerance assumes reasonably synchronized wall clocks.

### Block Size Limit
Serialized block (bincode) must not exceed **1,048,576 bytes**.

### Checkpoints
Once a checkpoint is set at height `H`, any block at height `≤ H` with a mismatching hash is rejected immediately.

## P2P Network Protocol

Slash uses **libp2p** with TCP + Noise + Yamux, gossipsub for broadcast, mdns for local discovery, identify for version exchange, and request-response for header-first sync, block download, onion unicast forwarding, and onion-key discovery.

### Gossipsub Topics
| Topic String | Content |
|--------------|---------|
| `slash_blocks` | Serialized `Block` (bincode). |
| `slash_txs` | Serialized `Tx` (bincode). |
| `slash_onion` | Serialized onion envelope bytes. |

### Request-Response Codec
Length-prefixed bincode: 4-byte little-endian length header, then the payload. Maximum frame size: 10 MiB. Larger frames are refused before deserialization.

### Request Types (`Req`)
```rust
enum Req {
    GetBlock(u64),               // height
    GetBlocks(u64, u64),         // [from, to)
    GetTip,
    GetHeaders(u64, u64),        // [from, to)
    GetOnionKey,                 // legacy, unauthenticated
    GetOnionKeyV2([u8; 32]),     // nonce challenge
    ForwardOnion(Vec<u8>),       // relay a peeled envelope
}
```

### Response Types (`Resp`)
```rust
enum Resp {
    Block(Option<Block>),
    Blocks(Vec<Block>),
    Tip(u64, [u8; 32]),
    Headers(Vec<BlockHeader>),
    OnionKey([u8; 32]),
    OnionKeyV2([u8; 32], [u8; 32], Vec<u8>), // nonce, key, Ed25519 sig over nonce||key
    Ack,
}
```

A relay's onion key enters the routing table only after its `OnionKeyV2` attestation verifies against the peer's Ed25519 identity, closing key-substitution attacks.

### Sync Algorithm (Header-First)
1. Poll tips from a sample of 8 peers per tick (full poll every 12 ticks).
2. On a taller tip, request headers, then validate heights, linkage, median time, difficulty schedule, and PoW.
3. Download full bodies, then validate and apply each block (page roots, transactions, governance rules).

### Peer Management
* Per-peer token buckets bound transaction, block, and onion relay rates.
* Inbound connections are capped node-wide (64) and per subnet (/24 IPv4, /64 IPv6: 8).
* Invalid blocks and failed attestations accumulate strikes; 3 strikes ban a peer with exponential backoff (60 s base, 3,600 s max).
* Peers idle for 5 minutes are evicted; onion key mappings are cleaned on disconnect.
* Bootstrap: DNS seeds, `bootstrap.json`, and a compiled-in default list; discovered addresses propagate through the Kademlia routing table and peer exchange.

---

## JSON-RPC API

JSON-RPC 2.0 over HTTP.

| Method | Params | Description |
|--------|--------|-------------|
| `getBalance` | `["hex_address"]` | Cell balance of an address. |
| `getBlock` | `[height]` | Full serialized block or `null`. |
| `sendRawTx` | `["hex_raw_tx"]` | Validate and queue into the pending buffer; returns the txid. |
| `getTip` | `[]` | `{height, hash}`. |
| `getDifficulty` | `[]` | Difficulty target for the next block. |
| `getPageProof` | `[cell_index]` | Merkle proof for the page containing the cell. |
| `getStatus` | `[]` | Health snapshot: height, hash, difficulty, pending count. |
| `getMempool` | `[]` | Pending buffer contents (hex) and queue depth, for fee estimation. |
| `getTreasuryState` | `[]` | Curve counters and signer keys. |
| `buildTreasuryBuy` | `["buyer_hex", amount]` | Cost and the unsigned mint transaction for the treasury signer. |
| `buildTreasurySell` | `["seller_hex", amount]` | Payout and the unsigned payout transaction for the treasury signer. |

Errors carry a machine-readable code, a message, and optional structured data. Requests are rate-limited per IP with token buckets.

Example:
```bash
curl -X POST http://localhost:9944 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"getTip","params":[],"id":1}'
```

---

## C / FFI Bindings

```c
// Select the data directory before any other call. Returns 0 on success.
int slash_init(const char* datadir);

// Generate a new keypair; returns the hex public key (free with slash_free_string).
char* slash_generate_keypair();

// Balance by hex public key.
unsigned long long slash_get_balance(const char* hex_public);

// Sign a 32-byte hash with a 32-byte secret key.
char* slash_sign_transaction(const char* hex_secret, const char* hex_payload);

// Verify a Merkle page proof; returns 1 when valid.
int slash_verify_page_proof(const char* hex_root, const char* hex_leaf_hash,
    unsigned long long leaf_index, const char* siblings_json);

void slash_free_string(char* s);
```

The library addresses all on-chain files through relative paths, so `slash_init` anchors the process working directory once, before any other call and from a moment when no other thread touches the library.

---

## Treasury & Economics

The treasury sells and buys back cells via a **linear bonding curve denominated in cells**. No fiat oracle exists: every economic statement is verifiable in state.

### Bonding Curve
```text
price_per_cell = 1 * (1 + total_sold / 1_000_000)
buy_price(amount)  = amount + amount * (2*total_sold + amount - 1) / (2*1_000_000)
sell_price(amount) = buy_price(amount) * 98 / 100
```

### Buying (atomic pair, same block)
1. `T_buy` — a normal buyer transaction paying `TREASURY_VAULT(cost)`.
2. `T_mint` — a treasury-signer-signed mint of `amount` cells to the buyer.

Consensus pairing: `T_mint` at index `i > 0` is valid iff a `T_buy` exists at some index `j < i` in the same block with `cost >= buy_price(amount)` evaluated at the running `total_sold` before the pair. One payment funds exactly one mint.

### Selling (atomic pair, same block)
1. `T_sell` — a normal transfer of `amount` cells to `TREASURY`.
2. `T_payout` — a treasury-signer-signed payout of `sell_price(amount)` from the vault.

The payout requires vault balance; 2% of the spread stays in the vault.

### Treasury Keys
* `vrf_public` — verifiable randomness.
* `signer_public` — authorizes treasury mint/payout. While `dao_v1` is active this key has no authority: treasury transactions are rejected in both validation paths and treasury moves execute exclusively through passed DAO proposals.
* `onion_public` — treasury onion endpoint.

### Dev Fund
* Address `DEV_FUND = [3u8; 32]`.
* Transfer share: while `dev_fund` is active and `dev_fee_bps > 0`, every user transaction carries an output to DEV_FUND of at least `max(total_out * dev_fee_bps / 10000, 1)` cells.
* Coinbase share: `subsidy * mine_fee_bps / 10000` cells while the rule is active.
* Both parameters are DAO-adjustable (`SetDevFee`/`SetMineFee` proposals); zero disables the corresponding share.
* Spends from DEV_FUND verify against `dev_fund_signer`, are refused while that key is all-zero, and are limited to one per block.

---

## Governance & Soft-Forks

### Version Bits
Deployments track a BIP-9-style lifecycle `Defined → Started → LockedIn → Active` (or `Failed`). Signals are counted **per retarget window**: the counter resets when a block opens a new window, and lock-in requires the threshold inside one completed window. Activation is deferred one full interval after lock-in.

| Field | Description |
|-------|-------------|
| `name` | Human-readable identifier. |
| `bit` | Bit position in the block version field. |
| `start_height` / `timeout_height` | Signaling window on the deployment timeline. |
| `threshold` | Signaling blocks required inside one window (1,512 = 75% of 2,016). |
| `status` | Lifecycle state. |
| `activation_height` | Scheduled activation once locked in. |
| `signals` | Tally inside the current window. |

### Built-In Deployments
| Deployment | Rule | Effect |
|------------|------|--------|
| `min_tx_v2` | `MinTxAmount { min: 100 }` | Reject transactions below 100 cells total output. |
| `smaller_blocks` | `MaxBlockSize { max_bytes: 524_288 }` | Halve the block size limit. |
| `scheme1_ready` | `AllowScheme1` | Permit `scheme = 1` transactions. |
| `require_v2` | `RequireBlockVersion2` | Reject blocks with `version < 2`. |
| `dev_fund` | `DevFund` | Require the dev-fund share on transfers and in the coinbase. |
| `dao_v1` | `DaoV1` | Enable memo-carried governance and the treasury sunset. |

Active rules are enforced against **both** blocks and transactions at validation time; mempool admission and block execution apply identical rule sets.

### DAO Lifecycle
1. **Submit** at height H: `snapshot_height = H`, votes accepted in `[H, H + 4032)`.
2. **Vote**: one address, one vote (first wins); weight = locked cells with `lock >= snapshot + 10,000`.
3. **Close** at `H + 4032`: quorum = 5% of snapshot locked supply; threshold = strict majority of cast weight.
4. **Execute** at `end + 1008`: payload applies through the canonical treasury selection; unexecutable payloads expire.

Open proposals are capped at 64; governance transactions are ordinary transfers with a memo and pay standard fees and dev-fund shares.

## Step-by-Step: Building a Wallet

### Step 1 — Key Generation
1. Generate 32 random bytes (`secret`), derive the Ed25519 public key.
2. Address = hex of the public key.
3. Encrypt `secret` with the user's password (Argon2id + AES-256-GCM); persist `salt`, `nonce`, `ciphertext`.

### Step 2 — Syncing Balance
* **RPC:** poll `getBalance(address)`.
* **Light client:** sync headers, verify PoW and difficulty per header, call `getPageProof(cell)` for ownership proofs.
* **Full tracking:** replay blocks via `GetBlocks`, maintaining owned ranges locally.

### Step 3 — Building a Transaction
1. Select input ranges covering amount + fee + dev-fund share.
2. Fee output to `FEE_VAULT`: at least `total_out / 200`.
3. Dev-fund output to `DEV_FUND`: at least `max(total_out * dev_fee_bps / 10000, 1)` while the rule is active.
4. Outputs pack inputs exactly in declaration order; conservation and the 50-cell minimum must hold.
5. Optionally set `lock` for staking (weight accrues when `lock >= snapshot + 10,000` at some future proposal snapshot).

### Step 4 — Signing
Compute the signature hash (sender, inputs, outputs, chain id, scheme, memo commitment), sign with Ed25519, place the 64-byte signature in `tx.sig`.

### Step 5 — Broadcasting
Serialize with bincode, hex-encode, `sendRawTx`; or publish to gossipsub topic `slash_txs`; or wrap in an onion and publish to `slash_onion`.

### Step 6 — Governance Operations
Serialize `DaoOp::SubmitProposal { payload }` or `DaoOp::Vote { proposal_id, approve }` with bincode, attach as `tx.memo`, re-sign (the memo is committed into the hash), and broadcast like any transfer.

### Step 7 — Confirmations
Poll `getTip` or listen on `slash_blocks`; match `txid = blake3(sig)`; wait for the desired confirmation depth.

---

## Light-Client Verification

### Page Proof Structure
```rust
struct PageProof {
    leaf_hash: [u8; 32],      // blake3(start || end || owner)
    siblings: Vec<[u8; 32]>,
    leaf_index: usize,
}
```

### Verification
```text
hash = proof.leaf_hash; idx = proof.leaf_index
for sibling in proof.siblings:
    h = blake3(idx % 2 == 0 ? hash || sibling : sibling || hash)
    hash = h; idx /= 2
assert hash == page_root
```

### Global Root
Blake3 over every page id paired with its root; pristine pages contribute `blake3(0 || page_size || TREASURY)`.

---

## Onion-Routed Transactions

### OnionTx Structure
```rust
struct OnionTx {
    layers: Vec<Layer>,        // 3 layers minimum
    inner: Vec<u8>,            // AES-GCM ciphertext of padded tx (2048 bytes)
    inner_nonce: [u8; 12],
    final_ephemeral: [u8; 32],
}

struct Layer {
    ephemeral: [u8; 32],
    nonce: [u8; 12],
    ciphertext: Vec<u8>,       // padded to exactly 1024 bytes
}
```

Construction requires at least three relays with attested keys (`GetOnionKeyV2`); the builder returns a typed error otherwise. Peeling: the relay decrypts its layer, reads the next-hop address, and forwards the remaining envelope via request-response unicast; the exit relay decrypts the inner transaction and submits it to the mempool. A relay's replay cache (10,000 identifiers, FIFO, persisted to `onion_seen.bin`) rejects duplicate envelopes across restarts.

---

## Storage & Persistence

| File / Directory | Format | Contents |
|------------------|--------|----------|
| `node_key.bin` | bincode | Ed25519 node identity. |
| `x25519.bin` | bincode | X25519 static onion secret. |
| `bootstrap.json` | JSON | Bootstrap multiaddresses. |
| `header.bin` | bincode | State header: page ids, locks, balance cache, treasury/dev-fund/DAO fields. |
| `pages/XXXX.bin` | bincode | One file per dirty page (4-digit hex page id). |
| `chain_blocks.bin` | bincode | Full block vector. |
| `chain_journal.bin` | length-prefixed records | Crash-recovery journal of applied blocks. |
| `chain_meta.bin` | bincode | Base height, checkpoints, deployments, chain id. |
| `manifest.bin` | bincode | Last consistent file triple; written last. |
| `snapshots/state_H.bin` | bincode | Full state snapshots (3 most recent retained). |
| `onion_seen.bin` | bincode | Persisted onion replay identifiers. |

Atomic write semantics everywhere: write to `.tmp`, fsync, atomic rename, fsync the parent directory. A crash therefore leaves either the previous or the next consistent state, never a torn file; the journal replays blocks committed after the last manifest.

## Constants & Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `N` | `1_000_000_000` | Total cells. |
| `PAGE_SIZE` | `65_536` | Cells per page. |
| `PAGE_COUNT` | `15_259` | Pages covering N. |
| `MIN` | `50` | Minimum cells per transaction. |
| `MIN_FEE_DENOMINATOR` | `200` | Fee ≥ total_out / 200. |
| `TREASURY` / `FEE_VAULT` / `TREASURY_VAULT` / `DEV_FUND` | `[0..3; 32]` | Well-known addresses. |
| `SUBSIDY_INITIAL` | `500` | Era-0 subsidy. |
| `HALVING_INTERVAL` | `420_480` | Blocks per era. |
| `EMISSION_END_ERA` | `9` | Zero-subsidy era boundary. |
| `MAX_TX_PER_BLOCK` | `1_000` | Transaction cap. |
| `MAX_BLOCK_SIZE_BYTES` | `1_048_576` | Block size limit. |
| `DIFFICULTY_ADJUSTMENT_INTERVAL` | `2_016` | Retarget period. |
| `TARGET_BLOCK_TIME_SECS` | `300` | Target spacing. |
| `MAX_REORG_DEPTH` | `100` | Reorg window. |
| `MAX_HISTORY` | `100` | State history depth. |
| `MEMPOOL_CAP` | `10_000` | Mempool transactions. |
| `PRUNED_KEEP_BLOCKS` | `10_000` | Pruned retention. |
| `MAX_LOCKED_CELLS` | `1_000_000` | Global lock cap. |
| `DAO_LOCK_MIN` | `10_000` | Weight lock horizon. |
| `DAO_QUORUM_BPS` | `500` | Quorum (5%). |
| `DAO_THRESHOLD_BPS` | `5_000` | Majority threshold. |
| `DAO_VOTING_PERIOD` | `4_032` | Voting length. |
| `DAO_EXEC_DELAY` | `1_008` | Execution delay. |

---

## Error Handling Cheat-Sheet

| Error / Rejection Cause | Likely Reason |
|-------------------------|---------------|
| `InvalidPow` | Nonce does not satisfy difficulty. |
| `InvalidDifficulty` | Declared difficulty differs from the retargeted value. |
| `InvalidTimestamp` | Time at or below the median, or more than 2 hours ahead. |
| `InvalidHeight` | Height does not continue the expected sequence. |
| `InvalidCoinbase` | Coinbase missing, mis-positioned, wrong amount, wrong outputs, or dev share mismatch. |
| `InvalidTreasurySignature` | Non-coinbase treasury transaction without a valid signer signature (or any treasury transaction while `dao_v1` is active). |
| `InvalidPair` | Treasury mint/payout without a matching earlier payment in the same block. |
| `MinFeeNotMet` | Fee output below `total_out / 200`. |
| `DevFeeNotMet` | Dev-fund output below the required share while the rule is active. |
| `InvalidTx` | Conservation, ownership, signature, packing, lock, or lock-cap failure. |
| `InvalidPageRoot` | Recomputed page root differs from the commitment. |
| `Orphan` | Parent unknown; the block waits in the orphan pool. |
| `CheckpointViolation` | Hash mismatch at a checkpointed height. |
| `Duplicate` | Block already known. |

---

## Appendix: Complete JSON Schemas

### Block
```json
{
  "version": 1, "prev": "hex", "time": 1700000000, "height": 42,
  "nonce": 123456, "miner": "hex", "mined_cell": 500,
  "txs": [ "Tx objects" ],
  "fee_claims": [ { "start": 100, "end": 105, "to": "hex", "lock": null } ],
  "difficulty": 1000,
  "page_roots": { "0": "hex", "3": "hex" }
}
```

### Transaction
```json
{
  "from": "hex",
  "inputs": [[100, 105], [200, 210]],
  "outputs": [
    { "start": 100, "end": 110, "to": "hex", "lock": null },
    { "start": 200, "end": 210, "to": "hex", "lock": 50000 }
  ],
  "sig": "hex (64 bytes)", "scheme": 0,
  "memo": null
}
```

### PageProof
```json
{
  "page_id": 0, "page_root": "hex", "leaf_hash": "hex",
  "leaf_index": 3, "siblings": ["hex", "hex"]
}
```
