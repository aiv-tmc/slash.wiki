Slash is a standalone Layer-1 blockchain that uses a **Paged Multi-Input State (PMIS)** instead of a traditional UTXO or account model. It offers:

* **1 billion cells** as the atomic unit of value.
* **RandomX proof-of-work** consensus (CPU-friendly, ASIC-resistant).
* **Adaptive governance** via BIP-9 style version bits.
* **Native onion routing** for transaction privacy.
* **Per-page Merkle trees** enabling compact light-client proofs.
* **Atomic cross-page transactions** with speculative execution and rollback.

This guide describes every data structure, wire format, and API surface you need to build a wallet, explorer, or exchange integration.

---

## Core Concepts: PMIS

### The Ledger is Cells
The global ledger consists of exactly **1,000,000,000 cells**, indexed `0` through `999,999,999`. A cell is the smallest indivisible unit of value. There are no “coins” or “accounts” in the traditional sense—only ownership over contiguous ranges of cells.

### Pages
Cells are partitioned into **pages** of **65,536 cells** each, yielding **15,259 pages** total. Page IDs are `0` through `15,258`.

| Page ID | Global Cell Range |
|---------|-------------------|
| 0 | `0 – 65,535` |
| 1 | `65,536 – 131,071` |
| ... | ... |
| 15,258 | `999,948,288 – 999,999,999` |

The last page is smaller because 1,000,000,000 is not a multiple of 65,536.

### Clean vs. Dirty Pages
* **Clean (pristine)** — A page that has never been modified. It is implicitly owned entirely by the **Treasury** (`[0u8; 32]`).
* **Dirty** — A page that has been mined or transferred. Dirty pages are stored in a sparse map and persisted to disk.

When a dirty page returns to a single range fully owned by the Treasury, it is **evicted** from memory/disk automatically.

### Ranges
Inside a page, ownership is tracked as a sorted list of **ranges**. Each range is:

```text
(start_offset, end_offset, owner_32_bytes)
```

Ranges are non-overlapping and contiguously cover the page. When two adjacent ranges share the same owner, they are merged automatically.

### Special Addresses
| Address (hex) | Name | Purpose |
|---------------|------|---------|
| `0000000000000000000000000000000000000000000000000000000000000000` | **Treasury** | Owns all unissued cells. Can mint cells in transactions without a signature. |
| `0101010101010101010101010101010101010101010101010101010101010101` | **Fee Vault** | Collects transaction fees. Miners claim from this address without a signature. |

---

## Cryptographic Primitives

All cryptographic operations used by Slash are standard, well-audited algorithms.

### Ed25519
* **Purpose:** Transaction signing and peer identity.
* **Key format:** 32-byte secret seed, 32-byte public key.
* **Signature format:** 64 bytes.

### X25519
* **Purpose:** Onion-routing key exchange.
* **Key format:** 32-byte static secret, 32-byte public key.
* **Usage:** Ephemeral-static ECDH to derive AES keys per hop.

### AES-256-GCM
* **Purpose:** Encrypt onion layers and wallet files.
* **Nonce:** 12 bytes (random per encryption).
* **Key:** 32 bytes, derived via X25519 shared secret or Argon2id.

### Blake3
* **Purpose:** General-purpose hashing.
* **Used for:** Transaction signature hashes, block hashes, Merkle tree nodes, and transaction IDs.

### Argon2id
* **Purpose:** Password-based key derivation for wallet encryption.
* **Parameters:** Default Argon2id (3 iterations, 64 MB memory, 4 parallelism lanes).

### VRF (ECVRF-RISTRETTO255-SHA512)
* **Purpose:** Treasury cell selection and verifiable randomness.
* **Proof size:** 96 bytes (compressed gamma + challenge scalar + response scalar).
* **Output size:** 32 bytes.

---

## Accounts, Addresses, and Keys

### Address Format
An address is simply the **32-byte Ed25519 public key**, encoded as **64 lowercase hex characters**. There is no checksum built into the address itself; validation relies on signature verification and proof-of-ownership.

Example:
```text
a1b2c3d4e5f6... (64 hex chars total)
```

### Key Generation (Pseudo-code)
```text
secret = random(32 bytes)
public = ed25519_public_key_from_secret(secret)
address = hex_encode(public)
```

### Wallet Encryption
Wallet files are encrypted with AES-256-GCM using a key derived from the user’s password via Argon2id.

On-disk format (bincode serialized):
```text
salt:     [u8; 16]
nonce:    [u8; 12]
ciphertext: Vec<u8>
```

---

## Transactions

### Transaction Structure

A transaction is a bincode-serialized struct with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `from` | `[u8; 32]` | Sender’s Ed25519 public key. Use `TREASURY` for minting. |
| `inputs` | `Vec<(u64, u64)>` | List of global cell ranges to spend. Each tuple is `(start, end)` exclusive. |
| `outputs` | `Vec<Output>` | List of output ranges. |
| `sig` | `Vec<u8>` | 64-byte Ed25519 signature (empty for Treasury transactions). |
| `scheme` | `u8` | Signature scheme identifier. `0` = default Ed25519. `1` = reserved for future post-quantum schemes (gated by soft-fork). |

#### Output Structure
| Field | Type | Description |
|-------|------|-------------|
| `start` | `u64` | Global start cell index. |
| `end` | `u64` | Global end cell index (exclusive). |
| `to` | `[u8; 32]` | Recipient address. |
| `lock` | `Option<u64>` | If `Some(H)`, every cell in this output is locked until block height `H`. |

### Transaction Validation Rules
For a transaction to be valid, **all** of the following must hold:

1. **Non-empty inputs** — `inputs` must not be empty.
2. **Conservation of cells** — `sum(inputs) == sum(outputs)`.
3. **Minimum output** — `total_out >= 50` cells.
4. **Known scheme** — `scheme` must be `0` or `1`. `1` is only allowed when the `AllowScheme1` soft-fork rule is active.
5. **Signature** — If `from != TREASURY`, the signature must be a valid Ed25519 signature over the transaction hash (see §5.3).
6. **Ownership** — Every cell in every input range must be owned by `from` at the current chain tip.
7. **Locks** — No input cell may be locked beyond the current block height.
8. **Output packing** — Outputs must exactly pack into the inputs in declaration order without gaps. If an input is `(100, 105)`, the outputs consuming it must start at `100` and sum to `5` cells contiguously.
9. **Per-page balance** — For cross-page transactions, each affected page must independently balance (input sum equals output sum on that page).

### Transaction Signature Hash
To sign a transaction, compute a **Blake3** hash of the following concatenated data:

```
blake3(
    from (32 bytes)
    || for each input (start as little-endian u64, end as little-endian u64)
    || for each output:
         start (le u64)
         || end (le u64)
         || to (32 bytes)
         || if lock is Some: lock (le u64)
    || chain_id (UTF-8 bytes, e.g. "/slash/2.0")
    || scheme (1 byte)
)
```

The resulting 32-byte digest is then signed with Ed25519.

> **Replay Protection:** The `chain_id` byte string prevents the same transaction from being replayed on testnet or future networks.

### Transaction ID
There is no explicit TXID field. For mempool deduplication and indexing, the TXID is defined as:
```text
txid = blake3(sig_bytes)
```

### Fee Model
Fees are not explicit gas payments. Instead, a transaction may include an output to `FEE_VAULT`. Miners later claim those cells in a block’s `fee_claims` field.

---

## Blocks and Consensus

### Block Structure

| Field | Type | Description |
|-------|------|-------------|
| `version` | `u32` | Block version. Soft-forks may require `>= 2`. |
| `prev` | `[u8; 32]` | Blake3 hash of the previous block header. |
| `time` | `u64` | Unix timestamp (seconds). |
| `height` | `u64` | Absolute block height (genesis = 0). |
| `nonce` | `u64` | RandomX nonce. |
| `miner` | `[u8; 32]` | Miner’s address (receives `mined_cell`). |
| `mined_cell` | `u64` | The single cell claimed as the PoW reward. |
| `txs` | `Vec<Tx>` | List of transactions (max 1,000). |
| `fee_claims` | `Vec<Output>` | Fee outputs claimed by the miner from `FEE_VAULT`. |
| `difficulty` | `u64` | Difficulty target for this block. |
| `page_roots` | `BTreeMap<u16, [u8; 32]>` | Merkle root of every dirty page after executing this block. |

### Block Header (Light)
For sync, a lighter header is used containing all fields except `txs` and `fee_claims`:

| Field | Type |
|-------|------|
| `version` | `u32` |
| `prev` | `[u8; 32]` |
| `time` | `u64` |
| `height` | `u64` |
| `nonce` | `u64` |
| `miner` | `[u8; 32]` |
| `mined_cell` | `u64` |
| `difficulty` | `u64` |
| `page_roots` | `BTreeMap<u16, [u8; 32]>` |

### Block Hash
The block hash is computed as **Blake3** over:

```
version (le u32)
|| prev (32)
|| time (le u64)
|| height (le u64)
|| nonce (le u64)
|| miner (32)
|| mined_cell (le u64)
|| difficulty (le u64)
|| body_hash (32)
```

#### Body Hash
The `body_hash` is Blake3 over all transactions and fee claims:

```
blake3(
    for each tx:
        from (32)
        || bincode(inputs)
        || bincode(outputs)
        || sig
        || scheme (1 byte)
    || for each fee_claim:
        start (le u64)
        || end (le u64)
        || to (32)
        || if lock is Some: lock (le u64)
)
```

This ensures that two blocks with identical header fields but different payloads produce different hashes.

### Proof-of-Work (RandomX)
The PoW function uses RandomX with the following input:

```
input = prev (32) || time (le u64) || height (le u64) || nonce (le u64) || miner (32)
```

Steps:
1. Obtain a RandomX context keyed by `prev`.
2. Hash the input.
3. Interpret the first 8 bytes of the output as a little-endian `u64` value.
4. The block is valid if `value % difficulty == 0`.
5. The reward cell is `value % 1_000_000_000`.

### Difficulty Adjustment
* **Interval:** Every 2,016 blocks.
* **Target spacing:** 120 seconds.
* **Formula:** `new_diff = old_diff * (2016 * 120) / actual_time`.
* **Clamp:** Maximum 4× increase or 4× decrease per interval. Minimum difficulty is `1`.

### Time Rules
* `time` must be **greater than** the median timestamp of the last 11 blocks.
* `time` must be **less than or equal to** `now + 2 hours` (network-adjusted clock).

### Block Size Limit
The serialized block (bincode) must not exceed **1,048,576 bytes** (1 MiB).

### Checkpoints
The chain supports hard checkpoints. Once a checkpoint is set at height `H`, any block at height `≤ H` with a hash mismatching the checkpoint is rejected immediately, preventing deep reorgs.

---

## P2P Network Protocol

Slash uses **libp2p** with the following sub-protocols:

| Protocol | Purpose |
|----------|---------|
| **TCP + Noise + Yamux** | Transport and encryption. |
| **Gossipsub** | Broadcast blocks, plaintext transactions, and onion envelopes. |
| **mdns** | Local peer discovery. |
| **identify** | Protocol version exchange and peer metadata. |
| **request-response** | Header-first sync, block download, onion unicast forwarding, onion-key discovery. |

### Gossipsub Topics
| Topic String | Content |
|--------------|---------|
| `slash_blocks` | Serialized `Block` (bincode). |
| `slash_txs` | Serialized `Tx` (bincode). |
| `slash_onion` | Serialized `OnionTx` (bincode). |

### Request-Response Codec
All request-response messages are **length-prefixed bincode**:

* 4-byte little-endian length header.
* Payload is bincode-encoded `Req` or `Resp`.

Maximum frame size: 10 MiB.

### Request Types (`Req`)
```rust
enum Req {
    GetBlock(u64),               // height
    GetBlocks(u64, u64),         // from, to (exclusive)
    GetTip,
    GetHeaders(u64, u64),        // from, to
    GetOnionKey,                 // ask peer for its X25519 pubkey
    ForwardOnion(Vec<u8>),       // relay a peeled onion envelope
}
```

### Response Types (`Resp`)
```rust
enum Resp {
    Block(Option<Block>),
    Blocks(Vec<Block>),
    Tip(u64, [u8; 32]),          // height, hash
    Headers(Vec<BlockHeader>),
    OnionKey([u8; 32]),
    Ack,
}
```

### Sync Algorithm (Header-First)
1. Connect to peers and learn their `PeerId`.
2. Send `GetTip` to several peers.
3. If a peer’s tip height > local tip height:
   a. Send `GetHeaders(local_height + 1, peer_tip + 1)`.
   b. Receive headers.
   c. Validate each header: correct height sequence, valid PoW, correct difficulty, valid timestamps.
   d. If all headers valid, send `GetBlocks(start, end)` for the full bodies.
   e. Validate and apply each block (check `page_roots`, execute transactions, enforce governance rules).

### Peer Management
* Peers that have not sent any message in 5 minutes are evicted.
* Onion key mappings are cleaned up when peers disconnect.
* Bootstrap seeds are loaded from `bootstrap.json` (array of multiaddresses).

---

## JSON-RPC API

The node exposes a JSON-RPC 2.0 HTTP endpoint.

### Endpoint
```
POST http://<host>:<rpc_port>/
Content-Type: application/json
```

### Methods

#### `getBalance`
Returns the cell count for an address.

**Params:** `["<hex_address>"]`  
**Returns:** `u64`

```json
// Request
{"jsonrpc":"2.0","method":"getBalance","params":["a1b2..."], "id":1}

// Response
{"jsonrpc":"2.0","id":1,"result":1500}
```

#### `getBlock`
Returns the full block at a given absolute height, or `null`.

**Params:** `[height]`  
**Returns:** `Block` object or `null`

```json
// Request
{"jsonrpc":"2.0","method":"getBlock","params":[42], "id":1}
```

#### `sendRawTx`
Validates a raw transaction and returns `true` if structurally valid.  
> **Note:** In the current reference implementation, this validates the transaction but does **not** inject it into the local mempool or broadcast it (see Limitation L6). To broadcast, submit the transaction into the P2P gossipsub layer or use a custom relay.

**Params:** `["<hex_raw_tx>"]` (hex-encoded bincode bytes)  
**Returns:** `bool`

#### `getTip`
Returns the current tip.

**Params:** `[]`  
**Returns:** `{"height": u64, "hash": "hex"}`

#### `getDifficulty`
Returns the difficulty target expected for the next block.

**Params:** `[]`  
**Returns:** `u64`

#### `getPageProof`
Returns a Merkle proof for the page containing the given cell.

**Params:** `[cell_index]`  
**Returns:**
```json
{
  "page_id": 0,
  "page_root": "hex",
  "leaf_hash": "hex",
  "leaf_index": 0,
  "siblings": ["hex", "hex", ...]
}
```

---

## C / FFI Bindings

The library exposes a C-compatible API for mobile and hardware-wallet integration.

```c
// Generate a new Ed25519 keypair. Returns hex-encoded public key.
// Caller must free the returned string with slash_free_string().
char* slash_generate_keypair();

// Query balance by hex-encoded 32-byte public key.
unsigned long long slash_get_balance(const char* hex_public);

// Sign a 32-byte hash with an Ed25519 secret key.
// hex_secret: 64 hex chars (32 bytes)
// hex_payload: 64 hex chars (32-byte blake3 hash)
// Returns hex-encoded signature. Caller must free.
char* slash_sign_transaction(const char* hex_secret, const char* hex_payload);

// Verify a Merkle page proof.
// Returns 1 if valid, 0 otherwise.
int slash_verify_page_proof(
    const char* hex_root,
    const char* hex_leaf_hash,
    unsigned long long leaf_index,
    const char* siblings_json   // JSON array of hex strings
);

// Free a string previously returned by the library.
void slash_free_string(char* s);
```

---

## Treasury & Economics

### Bonding Curve
The Treasury sells cells via a linear bonding curve:

```
price_per_cell = BASE_PRICE * (1 + total_sold / K)
```

Where:
* `BASE_PRICE` = 1 cent
* `K` = 1,000,000

The cost to buy `amount` cells is the discrete integral:

```
buy_price(amount) = amount * BASE_PRICE + (BASE_PRICE * (2*total_sold + amount - 1) * amount) / (2*K)
```

### Sell-Back Spread
When selling cells back to the Treasury, the refund is:

```
sell_price(amount) = buy_price(amount) * 0.98   // 2% spread stays in reserve
```

### Treasury Keys
The Treasury uses **key separation**:
* `vrf_public` — For verifiable randomness.
* `signer_public` — For administrative treasury transactions.
* `onion_public` — For treasury onion-routing endpoint.

---

## Governance & Soft-Forks

### Version Bits
Soft-forks are deployed using BIP-9 style version bits. Each deployment tracks:

| Field | Description |
|-------|-------------|
| `name` | Human-readable identifier. |
| `bit` | Bit position in the block version field. |
| `start_height` | When signaling begins. |
| `timeout_height` | Deadline for activation. |
| `threshold` | Number of signaling blocks required. |
| `status` | `Defined → Started → LockedIn → Active` or `Failed`. |
| `activation_height` | Scheduled height for `Active` transition. |
| `signals` | Running tally of signaling blocks. |

### Built-In Rules
| Deployment Name | Rule | Effect |
|-----------------|------|--------|
| `min_tx_v2` | `MinTxAmount { min: 100 }` | Reject transactions with total output < 100 cells. |
| `smaller_blocks` | `MaxBlockSize { max_bytes: 524_288 }` | Reduce max block size to 512 KiB. |
| `scheme1_ready` | `AllowScheme1` | Permit `scheme = 1` transactions. |
| `require_v2` | `RequireBlockVersion2` | Reject blocks with `version < 2`. |

Active rules are enforced against **both** blocks and transactions at validation time.

---

## Step-by-Step: Building a Wallet

This section provides a complete blueprint for building a non-custodial wallet.

### Project Architecture
```
wallet/
├── keychain/      # Ed25519 key generation & encrypted storage
├── sync/          # Header-first sync & block download
├── state/         # Local UTXO/range tracking
├── tx_builder/    # Input selection, output construction, signing
├── net/           # JSON-RPC client or libp2p dialer
└── ui/            # User interface
```

### Step 1 — Key Generation
1. Generate 32 random bytes (`secret`).
2. Derive the Ed25519 public key (`public`).
3. The address is `hex_encode(public)`.
4. Encrypt the secret with the user’s password (Argon2id + AES-256-GCM) and persist `salt`, `nonce`, `ciphertext`.

### Step 2 — Syncing Balance
**Option A: RPC (easiest)**
Poll `getBalance(address)` periodically.

**Option B: Light Client**
1. Sync headers via P2P `GetHeaders`.
2. For each new header, verify PoW and difficulty.
3. When the user needs to prove ownership of a specific cell, call `getPageProof(cell)` and verify the Merkle path against the header’s `page_root`.

**Option C: Full State Tracking**
Download full blocks via `GetBlocks`, replay every transaction, and maintain a local map of owned ranges. This gives full control and privacy but requires more bandwidth.

### Step 3 — Building a Transaction
1. **Select inputs** — Choose enough owned cell ranges to cover the amount + any fee.
2. **Build outputs**:
   * Recipient output(s).
   * Change output back to self (if any).
   * Optional fee output to `FEE_VAULT`.
   * Optional `lock` height for staking.
3. **Verify conservation** — `sum(inputs) == sum(outputs)`.
4. **Verify minimum** — `sum(outputs) >= 50`.
5. **Verify packing** — Outputs must start exactly at the first input start and pack contiguously with no gaps.

### Step 4 — Signing
1. Compute the **transaction signature hash** (see §5.3) using the current network identifier.
2. Sign the 32-byte hash with Ed25519.
3. Place the 64-byte signature into `tx.sig`.

### Step 5 — Broadcasting
**Via RPC:**
Serialize the transaction to bincode, hex-encode it, and call `sendRawTx`.  
> Note: As of v2.0, the reference RPC node validates but does not relay to the mempool. You may need to operate your own P2P node for propagation.

**Via P2P:**
1. Establish a libp2p connection to the network.
2. Publish the serialized `Tx` bytes to the gossipsub topic `slash_txs`.

**Via Onion (privacy):**
1. Discover 3 relay peers with known X25519 public keys.
2. Wrap the transaction in an `OnionTx` (see §14).
3. Publish the onion bytes to the gossipsub topic `slash_onion`.

### Step 6 — Confirmations
1. Poll `getTip` or listen for new blocks on `slash_blocks`.
2. Search incoming blocks for your transaction (match `txid = blake3(sig)`).
3. Wait for `N` confirmations (e.g., 6 blocks) before considering the payment final.

---

## Light-Client Verification

Light clients do not store the full state. They only need block headers and occasional proofs.

### Page Proof Structure
```rust
struct PageProof {
    leaf_hash: [u8; 32],      // blake3(start || end || owner)
    siblings: Vec<[u8; 32]>,  // Sibling hashes from leaf to root
    leaf_index: usize,        // Position in the sorted range list
}
```

### Verification Algorithm
Given a `page_root` from a trusted block header and a `PageProof`:

```text
hash = proof.leaf_hash
idx  = proof.leaf_index

for sibling in proof.siblings:
    h = blake3_new()
    if idx % 2 == 0:
        h.update(hash)
        h.update(sibling)
    else:
        h.update(sibling)
        h.update(hash)
    hash = h.finalize()
    idx = idx / 2

assert(hash == page_root)
```

### Global Root
For full-state verification, the **global root** is Blake3 over every page:

```text
for page_id in 0..15259:
    hasher.update(page_id as le u16)
    if page is dirty:
        hasher.update(page.merkle_root())
    else:
        hasher.update(pristine_root(page_id))
```

The `pristine_root` for any page is `blake3(0 || page_size || TREASURY)`.

---

## Onion-Routed Transactions

For privacy, transactions can be wrapped in a 3-hop onion envelope.

### OnionTx Structure
```rust
struct OnionTx {
    layers: Vec<Layer>,       // 3 layers minimum
    inner: Vec<u8>,           // AES-GCM ciphertext of padded tx (2048 bytes)
    inner_nonce: [u8; 12],
    final_ephemeral: [u8; 32], // X25519 pubkey for inner decryption
}

struct Layer {
    ephemeral: [u8; 32],      // X25519 ephemeral public key
    nonce: [u8; 12],
    ciphertext: Vec<u8>,      // Padded to exactly 1024 bytes
}
```

### Building an Onion (Conceptual)
1. Serialize the transaction to bincode.
2. Pad it to 2,048 bytes with a 2-byte little-endian length prefix + zeros.
3. Generate an ephemeral X25519 keypair for the exit relay.
4. Encrypt the padded tx with the shared secret (exit relay’s static pubkey + ephemeral secret).
5. For each preceding hop (middle, entry):
   a. Generate an ephemeral X25519 keypair.
   b. Encrypt the next-hop address (32 bytes) padded to 1,024 bytes.
   c. Build the `Layer`.

### Peeling (Relay Behavior)
When a node receives an `OnionTx`:
1. Take the first `Layer`.
2. Compute X25519 shared secret: `node_secret * layer.ephemeral`.
3. AES-GCM decrypt the ciphertext.
4. Unpad: read 2-byte length, extract the next-hop address.
5. If next-hop is all-zeros (`[0; 32]`), this node is the **exit relay**:
   a. Decrypt `inner` using `node_secret * final_ephemeral`.
   b. Deserialize the transaction and submit to mempool.
6. Otherwise, forward the remaining onion to the next relay via **request-response unicast** (`ForwardOnion`).

---

## Storage & Persistence Model

If you are building an indexer or a full node, you will encounter these on-disk files:

| File / Directory | Format | Contents |
|------------------|--------|----------|
| `node_key.bin` | bincode | Ed25519 secret seed for libp2p identity. |
| `x25519.bin` | bincode | X25519 static secret for onion routing. |
| `bootstrap.json` | JSON | Array of bootstrap multiaddresses. |
| `header.bin` | bincode | `Header { page_ids, locks, balance_cache }` |
| `pages/XXXX.bin` | bincode | One file per dirty page (filename is 4-digit hex page ID). |
| `chain_blocks.bin` | bincode | Entire `Vec<Block>`. |
| `chain_meta.bin` | bincode | `ChainMeta { base_height }` for pruned nodes. |
| `snapshots/state_H.bin` | bincode | Full state snapshot at height `H`. |
| `treasury.bin` | bincode | `TreasuryState`. |

### Atomic Write Semantics
All file writes follow the pattern:
1. Write to `<file>.tmp`.
2. `fsync` the temporary file.
3. Atomic `rename` to `<file>`.
4. `fsync` the parent directory.

This guarantees that readers never see a partially written file, even if the process crashes.

---

## Constants & Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `N` | `1_000_000_000` | Total cells. |
| `PAGE_SIZE` | `65_536` | Cells per page. |
| `PAGE_COUNT` | `15_259` | `ceil(N / PAGE_SIZE)`. |
| `MIN` | `50` | Minimum cells per transaction. |
| `TREASURY` | `[0u8; 32]` | Treasury address. |
| `FEE_VAULT` | `[1u8; 32]` | Fee collector address. |
| `MAX_TX_PER_BLOCK` | `1_000` | Transaction cap. |
| `MAX_BLOCK_SIZE_BYTES` | `1_048_576` | 1 MiB block limit. |
| `DIFFICULTY_ADJUSTMENT_INTERVAL` | `2_016` | Blocks between retargets. |
| `TARGET_BLOCK_TIME_SECS` | `120` | Target block time. |
| `MAX_REORG_DEPTH` | `100` | History kept for reorgs. |
| `MEMPOOL_CAP` | `10_000` | Max mempool transactions. |
| `PRUNED_KEEP_BLOCKS` | `10_000` | Blocks retained in pruned mode. |

---

## Error Handling Cheat-Sheet

| Error / Rejection Cause | Likely Reason |
|-------------------------|---------------|
| `InvalidPow` | Nonce does not satisfy difficulty. |
| `InvalidDifficulty` | Difficulty does not match retarget formula. |
| `InvalidTimestamp` | Block time ≤ median or > now + 2h. |
| `InvalidHeight` | Height does not equal expected next height. |
| `InvalidTx` | Transaction failed conservation, ownership, signature, or lock checks. |
| `InvalidPageRoot` | Recomputed page Merkle root does not match block header. |
| `Orphan` | Parent block is unknown. |
| `CheckpointViolation` | Block hash does not match a checkpoint at this height. |
| `Duplicate` | Block already exists in main chain, orphan pool, or side-fork map. |
| `SideFork` | Block extends a known fork but is not yet heavier than main chain. |

---

## Appendix: Complete JSON Schemas

### Block (JSON-RPC)
```json
{
  "version": 1,
  "prev": "0000...",
  "time": 1700000000,
  "height": 42,
  "nonce": 123456,
  "miner": "a1b2...",
  "mined_cell": 500,
  "txs": [ /* Tx objects */ ],
  "fee_claims": [
    {
      "start": 100,
      "end": 105,
      "to": "a1b2...",
      "lock": null
    }
  ],
  "difficulty": 1000,
  "page_roots": {
    "0": "c3d4...",
    "3": "e5f6..."
  }
}
```

### Transaction (JSON-RPC)
```json
{
  "from": "a1b2...",
  "inputs": [[100, 105], [200, 210]],
  "outputs": [
    {
      "start": 100,
      "end": 110,
      "to": "b2c3...",
      "lock": null
    },
    {
      "start": 110,
      "end": 115,
      "to": "a1b2...",
      "lock": null
    },
    {
      "start": 200,
      "end": 210,
      "to": "d4e5...",
      "lock": 50000
    }
  ],
  "sig": "deadbeef...",
  "scheme": 0
}
```

### PageProof (JSON-RPC)
```json
{
  "page_id": 0,
  "page_root": "c3d4...",
  "leaf_hash": "a1b2...",
  "leaf_index": 3,
  "siblings": ["e5f6...", "aabb...", "ccdd..."]
}
```
