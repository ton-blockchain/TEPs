- **TEP**: [0](https://github.com/ton-blockchain/TEPs/pull/0)
- **title**: Non-Custodial Ed25519 Stealth Addresses for Wallet V5R1
- **status**: Draft
- **type**: Contract Interface
- **authors**: [Obvel Contributors](https://github.com/obvel)
- **created**: 20.12.2026
- **replaces**: -
- **replaced by**: -

# Summary

This proposal specifies a non-interactive, non-custodial stealth-address protocol (`scheme_id = 1`, "Obvel v1") compatible with standard `WalletContractV5R1` (W5) accounts on TON. A recipient publishes one static `st:ton:` stealth meta-address. Each sender independently derives a fresh one-time W5 address and attaches a 38-byte inline announcement (`0x53544549`) inside a TEP-74 Jetton `forward_payload` (with `forward_ton_amount > 0`) or native transfer body (**Mode A**, core profile), with an optional stateless zero-TVL announcement registry contract (**Mode B**) for flows that cannot carry inline binary payloads. Recipients scan announcements watch-only using a 1-byte view tag and spend funds using raw-scalar Ed25519 signatures verified by TVM `CHKSIGNU` with zero wallet contract changes and zero pooled TVL.

In the reference implementation, the end-to-end Mode A TEP-74 receive and gasless W5 spend flow (`w5_internal_signed_request`, `0x73696e74`) has been experimentally verified on **TON Testnet** using a test TEP-74 Jetton and a self-hosted W5 relayer, deploying and spending from an `uninit` stealth W5 account holding `1 nanoTON` prior to withdrawal ([`scripts/testnet-jetton-proof.json`](https://github.com/obvel/obvel/blob/main/scripts/testnet-jetton-proof.json)). While `WalletContractV5R1` itself is an audited TON contract and the reference implementation includes CI-checked Lean 4 proofs, Kani harnesses, and 3-way differential test vectors, **the stealth scheme, Rust/WASM core, and Mode B registry have not yet undergone an independent external security audit**; external cryptographic and interoperability review is an explicit goal of this draft.

# Motivation

On TON, sharing a static wallet address (`UQ...` / `EQ...`) to receive a single invoice or payment exposes the recipient's total balance, historical inflows, and counterparty graph to every sender. This creates a practical barrier for freelancers paid in USDT or GRAM, Telegram merchants, and B2B payouts.

Existing workarounds carry structural trade-offs:

- **Custodial bots / centralized wallets:** require trusting an intermediary with custody and account-freeze risk.
- **Pooled smart-contract mixers:** accumulate shared TVL (creating high-value exploit targets) and lack selective auditability for legitimate accounting.

TON already provides two primitives that make non-custodial stealth addresses practical without custom wallet contracts:

1. **Standard `WalletContractV5R1` (W5)** with `w5_internal_signed_request` (`0x73696e74`), allowing a gasless relayer to deploy and execute a TEP-74 Jetton withdrawal from an `uninit` one-time address that holds only the `1 nanoTON` forwarded by a TEP-74 `transfer_notification`.
2. **TVM `CHKSIGNU`**, which verifies RFC 8032 Ed25519 signatures over arbitrary canonical scalars without requiring seed clamping.

Standardizing key derivation, Mode A inline announcements, optional Mode B registry messages, and compact scanner records enables independent TON wallets, payment links, and indexers to interoperate cleanly.

# Guide

1. **Setup (Recipient):** Generate a master stealth key pair consisting of a spend key pair `(s_spend, P_spend)` and a view key pair `(s_view, P_view)`. Share the public 93-character meta-address `st:ton:<base64url(P_spend || P_view)>`.
2. **Payment (Sender, Core Profile — Mode A):**
   - Decode and validate `(P_spend, P_view)` from the recipient's `st:ton:` meta-address.
   - Sample a fresh ephemeral scalar `r`, compute `R_eph = r * G`, shared secret `ss`, 1-byte `view_tag = ss[0]`, and scalar tweak `t`.
   - Derive the one-time public key `P_stealth = P_spend + t * G` and compute the standard `WalletContractV5R1` non-bounceable address (`UQ...` on mainnet, `0Q...` on testnet).
   - For TEP-74 Jettons, send `transfer` (`0x0f8a7ea5`) to the sender's Jetton wallet with `destination = stealth_w5`, **`forward_ton_amount >= 1` nanoTON**, and `forward_payload` containing the 38-byte `stealth_inline_payload` (`0x53544549`). For native GRAM transfers, put the 38-byte payload directly in the internal message body.
3. **Payment from Legacy Wallets / Exchanges (Clarification):**
   - **Recipient-derived invoice (no on-chain announcement):** If the recipient derives the one-time `UQ...` address themselves (e.g., via a payment QR/link) and retains `R_eph` locally, *any* legacy wallet or centralized exchange can pay `UQ...` with a plain transfer. Recovery after total local state loss then depends on a local invoice backup rather than on-chain scanning.
   - **Sender-derived via Mode B (separate registry tx):** If a sender starts only from `st:ton:` and their transfer cannot carry a Mode A binary `forward_payload`, an announcement MUST still be published separately to the Mode B registry (§6.2). In the reference flow, a TON Connect dApp/SDK batches the transfer and `announce_stealth` in one confirmation, or an auxiliary client/relayer submits `announce_stealth` (the message contains only public values and grants no custody).
   - **Plain transfer with no announcement:** If a sender derives a stealth address from `st:ton:` and sends a plain transfer from an exchange without emitting Mode A or Mode B (and without sharing `R_eph` out-of-band), the recipient **cannot** discover the payment via chain scanning.
4. **Discovery (Recipient, Watch-Only):** Using only `(P_spend, P_view, s_view)` (which cannot spend funds), scan Mode A `transfer_notification` / transfer bodies (and optionally Mode B registry events). Reject ~99.61% of non-matching records in one scalar multiplication via the 1-byte `view_tag`. For matches, enforce full prime-order validation and verify the derived W5 address hash.
5. **Spending (Recipient):** Compute the one-time canonical spending scalar `a_stealth = (s_spend + t) mod L` and sign standard W5 internal/external transfer cells using raw-scalar Ed25519 signing (§5).

# Specification

> The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## 1. Conformance Profiles

To provide an unambiguous interoperability bar for independent wallets and indexers, this specification separates normative profiles from informative extensions:

| Profile | Status | Required Sections | Intended Implementers |
| :--- | :--- | :--- | :--- |
| **`Obvel v1 / Mode A` (Core)** | **REQUIRED** for v1 conformance | §2, §3, §4, §5, §6, §7.1, §7.3, §8 | All conforming wallets, payment SDKs, and indexers |
| **`Obvel v1 / Mode B` (Registry)** | **OPTIONAL** profile | Core + §7.2 | Senders/dApps requiring out-of-band on-chain announcements; indexers opting to track legacy-wallet fallback events |
| **Receipts & Gasless Guard** | **Informative** (Appendices A–B) | Not required for v1 conformance | Optional application-layer UX & relayer safety features |

An implementation claiming **"Obvel v1 support"** MUST implement the full **Core Profile (`Mode A`)** and pass all 13 deterministic positive and negative test vectors (§8). Implementations MAY additionally advertise **`Mode B`** support.

## 2. Cryptographic Parameters & Point Validation

- **Group:** Twisted Edwards Curve25519 (RFC 8032 / Ed25519) with base point `G` and prime subgroup order:
  ```text
  L = 2^252 + 27742317777372353535851937790883648493
  ```
- **Scalar encoding:** All scalars are 32-byte little-endian unsigned integers strictly in `[1, L - 1]`. Implementations MUST reject scalar `0` and any non-canonical scalar `>= L`.
- **Domain separators:** Exact case-sensitive ASCII byte strings with no trailing NUL byte:
  ```text
  DOMAIN_MASTER_SPEND = "TON-STEALTH-V1-MASTER-SPEND"   (27 bytes)
  DOMAIN_MASTER_VIEW  = "TON-STEALTH-V1-MASTER-VIEW"    (26 bytes)
  DOMAIN_ECDH         = "TON-STEALTH-V1-ECDH"           (19 bytes)
  DOMAIN_TWEAK        = "TON-STEALTH-V1-TWEAK"          (20 bytes)
  DOMAIN_NONCE        = "TON-STEALTH-V1-NONCE"          (20 bytes)
  ```
- **Point validation rules (MUST):** Every 32-byte compressed Ed25519 point `P` accepted as `P_spend`, `P_view`, `R_eph`, or `P_stealth` MUST satisfy:
  1. Canonical decompression (`compress(decompress(bytes)) == bytes`, rejecting `y >= 2^255 - 19` and non-canonical sign bits on `y = 0`).
  2. Non-small-order (`[8]P != O`), rejecting the identity point and all 8-torsion points (also required by TVM Global Version 14 `CHKSIGNU`).
  3. Prime-order subgroup membership (`[L]P == O`), eliminating small-subgroup key-recovery attacks on ECDH.

## 3. Master Keys & Meta-Address Wire Format

Given a 32-byte CSPRNG master seed `sigma`:

```text
s_spend = SHA-512(DOMAIN_MASTER_SPEND || sigma) mod L    (reject if 0)
s_view  = SHA-512(DOMAIN_MASTER_VIEW  || sigma) mod L    (reject if 0)
P_spend = s_spend * G
P_view  = s_view  * G
```

where `SHA-512(...) mod L` interprets the 64-byte digest as a 512-bit little-endian unsigned integer reduced modulo `L` (wide reduction).

The canonical text encoding of a `StealthMetaAddress` is:

```text
st:ton:<base64url_nopad(P_spend[32] || P_view[32])>
```

The decoded payload length MUST equal exactly 64 bytes (86 unpadded base64url characters after `st:ton:`). Decoders MUST validate both `P_spend` and `P_view` per §2.

## 4. Sender Derivation & Watch-Only Scanning

### 4.1. Sender Derivation

Given validated `(P_spend, P_view)` and `network` (`mainnet` or `testnet`):

1. Sample 64 uniform random bytes from a CSPRNG, wide-reduce mod `L` to `r` in `[1, L - 1]` (retry if `r == 0`), and compute `R_eph = r * G`.
2. Compute shared point `S = r * P_view`.
3. Compute the 64-byte shared secret binding all public keys (preventing key-substitution attacks):
   ```text
   ss       = SHA-512(DOMAIN_ECDH || S || R_eph || P_spend || P_view)
   view_tag = ss[0]
   t        = SHA-512(DOMAIN_TWEAK || ss) mod L     (retry from step 1 if t == 0)
   ```
   All points (`S`, `R_eph`, `P_spend`, `P_view`) are encoded as 32-byte canonical compressed Ed25519 points.
4. Compute `P_stealth = P_spend + t * G` and validate `P_stealth` per §2.
5. Derive the workchain-0 `WalletContractV5R1` address (§6) for `public_key = P_stealth`.
6. Send funds to the **non-bounceable** address (`UQ...` mainnet / `0Q...` testnet) and emit the Mode A inline announcement (§7.1) or optional Mode B registry announcement (§7.2).

### 4.2. Watch-Only Recipient Scanning

Using only `(P_spend, P_view, s_view)` (watch-only safe):

1. Precompute `s_view_inv8 = (s_view * 8^(-1)) mod L`.
2. For each candidate announcement `(R_eph, view_tag, expected_addr_hash?)`:
   a. Decompress `R_eph`; skip if invalid.
   b. Compute cofactor-cleared point `C = [8]R_eph` (3 point doublings). If `C == O`, reject (`InvalidPointOrder`). Clearing the cofactor prevents leaking any bits of `s_view mod 8` on adversarial mixed-order points.
   c. Compute `S = s_view_inv8 * C` (identical to `s_view * R_eph` for all `R_eph` in the prime-order subgroup) and `ss` per §4.1.
   d. **View-tag fast-reject:** if `ss[0] != view_tag`, skip immediately.
   e. On view-tag match, enforce full §2 validation (`[L]R_eph == O` and canonical encoding) on `R_eph` before accepting.
   f. Compute `t`, `P_stealth = P_spend + t * G`, validate `P_stealth` per §2, derive the W5 address (§6), and verify `addr_hash == expected_addr_hash` when present.

## 5. Raw-Scalar Ed25519 Signing (TVM `CHKSIGNU` Compatible)

Because additive derivation `a_stealth = (s_spend + t) mod L` produces a uniform scalar modulo `L` without an RFC 8032 seed pre-image or bit-clamping, implementations MUST sign directly with the canonical scalar `a_stealth` using deterministic domain-separated nonces:

1. Validate `s_spend` and `t` strictly in `[1, L - 1]`. Compute `a_stealth = (s_spend + t) mod L` (abort if `0`) and `P_stealth = a_stealth * G`.
2. Compute deterministic 32-byte nonce prefix:
   ```text
   prefix = SHA-512(DOMAIN_NONCE || s_spend || t)[0..32]
   ```
3. For message `M` (for TON W5 transfers, the 32-byte signing cell hash):
   ```text
   r_sig = SHA-512(prefix || M) mod L
   R     = r_sig * G
   k     = SHA-512(R || P_stealth || M) mod L
   S     = (r_sig + k * a_stealth) mod L
   sig   = R[32] || S[32]
   ```

The 64-byte signature `sig` satisfies standard RFC 8032 strict verification (`S * G == R + k * P_stealth`, `0 <= S < L`) and passes TON TVM `CHKSIGNU` with zero contract modifications.

## 6. Deterministic `WalletContractV5R1` Address Derivation

Stealth accounts MUST use the canonical `WalletContractV5R1` contract:

- **Code Hash:** `20834b7b72b112147e1b2fb457b84e74d1a30f04f737d4f62a668e9552d2b72f`
- **Code Depth:** `6`
- **Workchain:** `0`
- **Default `wallet_id`:** `0x7FFFFF11` (mainnet, `network_global_id = -239`) or `0x7FFFFFFD` (testnet, `network_global_id = -3`)
- **Initial `data` cell (322 bits, 0 references):**
  ```tlb
  wallet_v5r1_data$_
    is_signature_allowed:Bool      // 1
    seqno:uint32                   // 0
    wallet_id:uint32               // 0x7FFFFF11 (mainnet) or 0x7FFFFFFD (testnet)
    public_key:bits256             // P_stealth
    extensions:(HashmapE 256 int1) // 0 (empty)
    = WalletV5R1Data;
  ```
- **`StateInit` cell (5 bits, 2 references `[code, data]`):** standard `StateInit` with `split_depth=0`, `special=0`, `code=1`, `data=1`, `library=0`. The account hash is the TVM Cell Representation Hash (SHA-256) of `StateInit`.

## 7. Announcement Transport Wire Formats

### 7.1. Core Profile — Mode A Inline Payload (`0x53544549`, REQUIRED)

Mode A embeds a 38-byte (304-bit) header directly inside a TEP-74 Jetton `forward_payload` or a native GRAM transfer body, requiring **0 extra transactions** and **0 central registry shard contention**:

```tlb
stealth_inline_payload#53544549
  scheme_id:uint8              // 1 = Ed25519 + WalletContractV5R1
  view_tag:uint8               // ss[0]
  ephemeral_pubkey:bits256     // compressed Ed25519 point R_eph
  = ForwardPayload;            // 304 bits (38 bytes); optional trailing memo bits inline
```

The 32-bit opcode `0x53544549` is ASCII `"STEI"` (Stealth Inline).

**Normative TEP-74 Jetton requirements for Mode A (MUST):**
1. Per TEP-74, a Jetton wallet emits `transfer_notification#7362d09c` carrying `forward_payload` to the recipient W5 address **only if `forward_ton_amount > 0`**. If `forward_ton_amount == 0`, the Jetton transfer succeeds on-chain without emitting `transfer_notification`, and Mode A scanners observing `transfer_notification` will not see the announcement.
2. Therefore, Mode A Jetton senders **MUST** set `forward_ton_amount >= 1` nanoTON (e.g., `1` nanoTON) and attach sufficient TON gas to cover the Jetton wallet transfer + notification hops.
3. Senders MAY encode `forward_payload` either inline (`Either X ^X = left`) or as a single child reference (`right`, as required by TEP-74 when the `transfer` cell lacks 304 free bits). Recipients and indexers MUST parse both `Either` encodings of `forward_payload` inside `transfer_notification#7362d09c`, extracting `stealth_addr_hash` from the destination W5 account address of the `transfer_notification` message.

### 7.2. Optional Profile — Mode B Zero-TVL Announcement Registry (`0x53544541` / `0x53544542`)

When the transfer itself cannot carry a Mode A binary `forward_payload`, a sender (via TON Connect batching) or a non-custodial auxiliary submitter MAY send `announce_stealth` (`0x53544541`, ASCII `"STEA"`) to a stateless registry contract, which emits an external-out log `stealth_announcement_event` (`0x53544542`, ASCII `"STEB"`).

Both messages store `metadata` directly as **inline remaining bits in the same root cell with `0` child references** (no `Maybe` tag bit and no `^Cell` reference), matching `RemainingBitsAndRefs` in Tolk 1.5 (`contracts/registry.tolk`) and `Slice as remaining` in Tact (`contracts/registry.tact`):

```tlb
// Root cell: 560..944 bits, 0 references (no Maybe bit, no child ref)
announce_stealth#53544541
  scheme_id:uint8              // MUST be 1
  view_tag:uint8               // ss[0]
  ephemeral_pubkey:bits256     // compressed Ed25519 point R_eph (MUST be non-zero)
  stealth_addr_hash:bits256    // workchain-0 W5 StateInit hash
  metadata:(bits n)            // 0 <= n <= 384 inline remaining bits in the same cell; 0 refs
  = InternalMsgBody;

// External-out log body: 592..976 bits (<= 1023), 0 references
stealth_announcement_event#53544542
  scheme_id:uint8
  view_tag:uint8
  ephemeral_pubkey:bits256
  stealth_addr_hash:bits256
  timestamp:uint32             // block unix timestamp
  metadata:(bits n)            // 0 <= n <= 384 inline remaining bits; 0 refs
  = ExternalOutMsgBody;
```

Mode B registry implementations MUST enforce `scheme_id == 1`, `ephemeral_pubkey != 0`, `remaining_bits(metadata) <= 384`, and `remaining_refs(metadata) == 0` (preventing TVM Cell Overflow, exit code 8), MUST retain at most `0.01 TON` storage reserve (`0` Jettons), and MUST refund all excess TON to the sender.

### 7.3. Compact Binary Scanner Stream (65 Bytes / Record)

Indexers serving historical announcements (from Mode A and/or Mode B) to mobile/WASM clients SHOULD expose packed contiguous 65-byte records:

```text
Offset  Size  Field
0       32    ephemeral_pubkey   (compressed Ed25519 point R_eph)
32       1    view_tag           (ss[0])
33      32    stealth_addr_hash  (workchain-0 W5 StateInit hash)
```

## 8. Normative Test Vectors

Complete cross-language vectors (8 positive mainnet/testnet vectors + 5 adversarial negative vectors) are maintained in [`test-vectors/obvel-v1-vectors.json`](https://github.com/obvel/obvel/blob/main/test-vectors/obvel-v1-vectors.json) and verified across pure Python, Rust/WASM, and `@ton/ton` + `@ton/crypto`.

### Vector `obvel-v1-tv-02` (Mainnet) & `obvel-v1-tv-03` (Testnet)

```text
master_seed       = 4242424242424242424242424242424242424242424242424242424242424242
ephemeral_scalar  = 0700000000000000000000000000000000000000000000000000000000000000
message_hash      = abababababababababababababababababababababababababababababababab

spend_scalar      = d683c254608c60bea7294ea5b71d6e154984351b6b810e1d7aff9bbc26385d0d
view_scalar       = ffe7b29adfd6b0d28c9031c016e4804cacca747bc0e0499fa3fa6ff16830c207
spend_pubkey      = 7d9f6038753bca1a3a49d85fa6e121e3edfb9d24538f7e39f2aeb80c157ed4a8
view_pubkey       = 05e0bcec84db660f1e3cc52c6f5d54ea5f91ae8de0d2b7833e025ae69b916e6f
meta_address      = st:ton:fZ9gOHU7yho6SdhfpuEh4-37nSRTj3458q64DBV-1KgF4LzshNtmDx48xSxvXVTqX5GujeDSt4M-Alrmm5Fubw

ephemeral_pubkey  = b862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b1
shared_point      = 214a7b7897e3de0220659259e713fe2517f6cc9522d005c33ed629f79cb16870
view_tag          = 0xab (171)
tweak             = 9b3c0ba286cfb7e403d0de11a26966dab100c535d6ba87c34b38ee4ee537950d
stealth_pubkey    = 4dcd7cb2b40ebefa6dd07da52bd151fb356c40ac2bafa8d11c651c9c3ed982d3
stealth_scalar    = 84ecd799ccf8054bd55c35147b8df5dafa84fa50413c96e0c5378a0b0c70f20a
signature         = c31fac8ae510a2c747afb7e546914b45f3eb62d3c199e157c1694a4de8ac759a2fed25eba729a450e66bb5c45c1c7dbb611847ac7e0f87c11c0c9440069cc805

w5_mainnet_raw    = 0:17209fe4a8b0fd1dc24c1c33bd4addb5712cf6102bcccce9ca7cc860de6b3446
w5_mainnet_uq     = UQAXIJ_kqLD9HcJMHDO9St21cSz2ECvMzOnKfMhg3ms0Ro78
w5_testnet_raw    = 0:0abc413f2150f15325c1ea0fafb1a9e6837e0573c636f747b096524df1ef8714
w5_testnet_0q     = 0QAKvEE_IVDxUyXB6g-vsanmg34Fc8Y290ewllJN8e-HFOP1
```

### Complete Serialized Cell Vectors (`obvel-v1-tv-02`, Mainnet)

```text
# Mode A inline payload (304 bits, 0 refs)
mode_a_raw_hex    = 5354454901abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b1
mode_a_boc_hex    = b5ee9c7241010101002800004c5354454901abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b1daeaa6e9

# Mode B announce_stealth — empty metadata (560 bits, 0 refs)
mode_b_empty_raw  = 5354454101abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b117209fe4a8b0fd1dc24c1c33bd4addb5712cf6102bcccce9ca7cc860de6b3446
mode_b_empty_boc  = b5ee9c7241010101004800008c5354454101abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b117209fe4a8b0fd1dc24c1c33bd4addb5712cf6102bcccce9ca7cc860de6b34466fa4e594

# Mode B announce_stealth — inline UTF-8 metadata "inv-42" (608 bits, 0 refs)
mode_b_meta_raw   = 5354454101abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b117209fe4a8b0fd1dc24c1c33bd4addb5712cf6102bcccce9ca7cc860de6b3446696e762d3432
mode_b_meta_boc   = b5ee9c7241010101004e0000985354454101abb862409fb5c4c4123df2abf7462b88f041ad36dd6864ce872fd5472be363c5b117209fe4a8b0fd1dc24c1c33bd4addb5712cf6102bcccce9ca7cc860de6b3446696e762d34325030fb05
```

# Drawbacks

- **Passive-observer unlinkability only:** Stealth addresses break the on-chain link between a recipient's published identity and incoming payments, but they do not hide amounts, timing, or sender addresses. Consolidating multiple stealth outputs into a single static destination address links those outputs retroactively.
- **No direct 24-word mnemonic import for individual stealth accounts:** Because `a_stealth` is an un-clamped canonical scalar modulo `L`, existing TON wallet apps cannot import an individual stealth account via a standard 24-word mnemonic; spending requires a wallet supporting raw-scalar Ed25519 signing (or `@obvel/sdk`'s `createTonW5Signer`).
- **Scanning cost scales linearly with global announcements:** Even with 1-byte view tags (~3.8x measured speedup, ~14.4k announcements/s single-thread in WASM, ~43k/s across 4 Web Workers), historical recovery from scratch requires downloading compact 65-byte records (`~62 MB` per 1,000,000 announcements) or trusting a watch-only indexer.
- **RPC metadata correlation:** Querying balances of discovered stealth addresses directly from a single IP leaks address clustering to the RPC provider unless proxied, delayed, or batched.
- **Audit status:** While standard `WalletContractV5R1` is audited, this stealth protocol and its reference Rust/WASM and Tolk 1.5 implementations have not yet received an independent third-party security audit.

# Rationale and alternatives

- **Why standard `WalletContractV5R1` instead of a custom stealth wallet contract:** Reusing audited W5 preserves immediate compatibility with TON Connect, existing explorers, and W5 gasless signing (`0x73696e74`), while guaranteeing zero custom contract custody risk.
- **Why Mode A inline `forward_payload` is the Core Profile:** On TON's sharded architecture, forcing every global payment through a single Mode B announcement contract creates an avoidable shard hotspot and doubles transaction count. Mode A piggybacks 38 bytes directly on the TEP-74 `forward_payload` already transmitted in Jetton transfers when `forward_ton_amount > 0`, reserving Mode B as an optional fallback profile.
- **Why cofactor-cleared scanning (`[8]R_eph` with `s_view * 8^(-1) mod L`):** Checking full `[L]R_eph == O` on every candidate announcement roughly doubles scanning cost. Multiplying by 8 (3 point doublings) annihilates any 8-torsion component before scalar multiplication (zero bits of `s_view mod 8` leaked), while full prime-order validation is enforced on the ~0.39% of records that match the view tag.
- **Why inline remaining bits for Mode B `metadata`:** Storing up to 384 bits directly in the root cell avoids a child cell allocation and keeps both `announce_stealth` (`<= 944 bits`) and `stealth_announcement_event` (`<= 976 bits`) safely below the 1023-bit TVM cell limit with `0` references.

# Prior art

- **Ethereum ERC-5564 / ERC-6538:** Established stealth meta-addresses, 1-byte view tags, and zero-TVL announcement registries on EVM. This TEP adapts the model from secp256k1 to cofactor-8 Ed25519, elevates Mode A inline TEP-74 payloads to the core profile for TON's sharded architecture, and uses W5 `0x73696e74` for gasless Jetton withdrawals.
- **Monero Stealth Addresses:** Pioneered additive Ed25519 stealth derivation (`Hs(rA)G + B`) and 1-byte view tags in production. This TEP omits RingCT/MLSAG to preserve native TON account-model compatibility and watch-only auditability.
- **Bitcoin BIP-352 (Silent Payments):** Eliminates separate announcements on UTXO chains by deriving ECDH secrets from sender input keys. TON's account-based model and separate Jetton wallet contracts do not expose sender input keys on the recipient's Jetton wallet, making an explicit 38-byte `R_eph` header necessary.
- **Reference Implementation & Verification Artifacts:** [obvel/obvel](https://github.com/obvel/obvel) (`crates/stealth-core`, Tolk 1.5 `contracts/registry.tolk` at `215 B` BoC / `5,802` compute gas, npm [`@obvel/sdk`](https://www.npmjs.com/package/@obvel/sdk)). Automated checks in CI include 6 Lean 4 algebraic proofs (`0 sorry`), 5 Kani model-checking harnesses, and a live TON Testnet E2E run (`scripts/testnet-jetton-proof.json`, TXs `d5d0ff...` and `e6a88e...`). Independent third-party cryptographic review remains open.

# Unresolved questions

1. **Primary interoperability check:** *Can an independent wallet and indexer implement the same Mode A receive flow solely from this specification and its test vectors (`§8`) without inspecting the reference implementation?*
2. **TON DNS (`.ton`) record key:** Should a standard DNS record key (e.g., `sha256("stealth_meta_address")`) be standardized alongside this TEP or in a companion DNS TEP so wallets can resolve `alice.ton` directly to `st:ton:...`?
3. **`ton://` transfer URI extension:** Should a URI parameter (e.g., `ton://transfer/?stealth=<meta>`) be standardized so QR codes can invoke Mode A derivation natively inside Tonkeeper and MyTonWallet?
4. **Subwallet ID scope:** Should `scheme_id = 1` restrict derivation strictly to the default W5 `wallet_id` (`0x7FFFFF11` / `0x7FFFFFFD`), or allow optional subwallet IDs inside an extended meta-address version?

# Future possibilities

- **TON DNS stealth resolution:** Native resolution of `.ton` domains to `st:ton:` meta-addresses without centralized handle directories.
- **Gasless relayer standardization:** A standardized stealth-aware gasless relayer protocol with blind or batched fee settlement to reduce relayer-side metadata visibility.
- **Post-quantum scheme agility (`scheme_id >= 2`):** Combining the `scheme_id` versioning field with post-quantum reserve commitments (as introduced in TEP-911) once post-quantum signature verification opcodes are available in TVM.
- **Unlinkable consolidation (`scheme_id >= 2`):** Optional privacy-preserving consolidation using TVM BLS12-381 primitives while keeping `scheme_id = 1` wallets permanently spendable.

---

# Appendix A (Informative): Selective-Disclosure Payment Receipts (`obvel-rcpt:`)

*Non-normative — not required for Obvel v1 conformance.*

Applications offering provable payment receipts without exposing unrelated balances may sign a version 2 length-prefixed SHA-256 digest using raw-scalar Ed25519 (§5) under `a_stealth`:

```text
digest = SHA-256(
  "TON-STEALTH-V2-RECEIPT" || version:u8(2) ||
  lp(network) || lp(address) || stealth_pubkey[32] ||
  lp(amount)  || lp(note)    || issued_at:u64_be
)
```

where `lp(x) = (len(x) as u32_be) || x`. Verifiers re-derive the W5 address from `stealth_pubkey` and verify strict Ed25519 signature validity over `digest`.

# Appendix B (Informative): Gasless W5 Relayer Pre-Sign Guard

*Non-normative — not required for Obvel v1 conformance.*

When withdrawing TEP-74 Jettons from a `1 nanoTON` / `0 GRAM` stealth W5 address via an untrusted gasless relayer (`w5_internal_signed_request`, `0x73696e74`), clients SHOULD decode and validate every returned message before signing:

1. All outgoing messages target ONLY the expected TEP-74 Jetton wallet with opcode `0x0f8a7ea5`.
2. Exactly one user transfer matches the intended `destination` and `net_amount`.
3. Relayer commission does not exceed the client's configured ceiling, attached TON per message and `forward_ton_amount` are bounded, `has_other_actions == 0`, and `valid_until` lies within a short freshness window.
