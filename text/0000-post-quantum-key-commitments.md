- **TEP**: [0](https://github.com/ton-blockchain/TEPs/pull/0)
- **title**: Post-Quantum Reserve Key Commitments
- **status**: Draft
- **type**: Core
- **authors**: [EmelyanenkoK](https://github.com/EmelyanenkoK), [Victor S.](https://github.com/1IxI1)
- **created**: 11.12.2026
- **replaces**: -
- **replaced by**: -

# Summary

A TON wallet can publish commitments to its post-quantum reserve keys by sending an internal message to itself. The message carries the SHA-512 hashes of two public keys: **ML-DSA-44** and **SLH-DSA-SHA2-192s**. This proposal defines its body and how to recognize a publication in transaction history.

# Motivation

If Ed25519 signatures can one day be forged, a new Ed25519 signature alone will no longer distinguish the original wallet owner from someone who can forge one. A commitment recorded *before* that point gives a future migration protocol historical evidence against which to check a post-quantum key. Wallets and indexers need to agree on which bytes to hash and what counts as a publication. Publication does not activate a migration or guarantee recovery.

# Guide

To publish for an account, hash the two public keys, encode the hashes with the account address and network, and use that account to send the message to itself. Show the attached amount and estimated fee before the user confirms. Each account publishes separately.

An explorer can recognize the publication from the outgoing message alone. A wallet that holds the corresponding keys can also check whether the two published hashes match its own.

# Specification

> The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Compute the commitments

Compute one commitment for each public key:

- **ML-DSA-44:** SHA-512 of the 1,312-byte encoded public key `pk` defined by [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204).
- **SLH-DSA-SHA2-192s:** SHA-512 of the 48-byte public key `PK.seed || PK.root` defined by [FIPS 205](https://doi.org/10.6028/NIST.FIPS.205).

Hash the raw bytes, not a text encoding, DER wrapper, cell, or BoC. Store all 64 digest bytes in their original order, including leading zeroes. When deriving these keys from a mnemonic, publishers MUST follow [Post-Quantum Key Derivation for TON Wallets (proposal #621)](https://github.com/ton-blockchain/TEPs/pull/621).

## 2. Encode the reserve key publication

```tlb
reserve_keys#5253564b record:ReserveKeyRecord = InternalMsgBody;
reserve_key_record#02 network_global_id:int32 wallet:MsgAddressInt
  ml_dsa:MlDsa44Commitment slh_dsa:^SlhDsaSha2_192sCommitment = ReserveKeyRecord;
ml_dsa_44_sha512#01 public_key_hash:bits512 = MlDsa44Commitment;
slh_dsa_sha2_192s_sha512#02 public_key_hash:bits512 = SlhDsaSha2_192sCommitment;
```

The message body starts with the 32-bit opcode `0x5253564b` (ASCII `RSVK`, short for “reserve keys”), followed by the fixed 8-bit record tag `0x02`. `network_global_id` is the signed global ID of the chain on which the message is emitted (`-239` for mainnet, `-3` for testnet). `wallet` MUST be `addr_std` without anycast. Both cells MUST be ordinary and contain exactly the tags and fields shown: the root has 859 bits and one reference; the leaf has 520 bits and no references. There is no query ID or signature in the body.

## 3. Publish and recognize the record

A wallet app MUST obtain explicit user confirmation before publishing and SHOULD show the selected account, network, attached amount and estimated fee before confirmation. It MUST use the wallet's ordinary authorization to send an internal message **from the selected account to itself**. Neither a registry contract nor a separate signature over the record is required.

The recommended transfer amount is **0.001 GRAM (1,000,000 nanograms)**. The network fee is separate. A wallet MAY send **1 nanogram** instead. With only 1 nanogram available for gas, the receiving transaction skips its compute phase (`no_gas`). The outgoing message still publishes the commitments, but indexers that treat the failed receive as a failed action trace may omit the publication from account history.

A wallet MAY send the self-message with either `bounce = false` or `bounce = true`, although `bounce = false` is RECOMMENDED.

A reader MUST count a publication only when all of the following hold:

1. The wallet transaction actually emitted the internal message on chain. A signed request, an estimate, or a skipped send action (in the [action phase](https://docs.ton.org/foundations/whitepapers/tblkch#425-phases-of-an-ordinary-transaction)) is insufficient.
2. The message has `bounced = false`, regardless of its `bounce` flag, and `source = destination = body.wallet`, comparing workchain and account ID.
3. The complete body matches §2 and `network_global_id` matches the independently known network of that transaction.

The amount and the receiving transaction's compute result are **not** validity conditions. Seeing the outgoing and incoming sides is seeing the same publication, not two. A wallet reporting *your reserve keys are published* SHOULD additionally compare both hashes to its local keys.

## 4. Message encoding vectors

Using `network_global_id = -239` (mainnet), encode each pair of commitments and its wallet address as specified in §2. `body_hash` is the expected TON representation hash of the root cell, not a public-key commitment or a hash of the serialized BoC.

**Example 1 — leading zero in the ML-DSA-44 hash:**

```text
ml_dsa_hash  = 00342a64d9a6ca60c905b85054d21fbb9aefc1739d5d30e30de438480b4aea914631789af8f8ce3406aed9b9f50a0cc13d09806e267e00517058b95a99d264bc
slh_dsa_hash = 8e060ed8829e43ff0d7c3abd893fce1c5bac36f36ea473a4ef4932955203339f891d8d6e23791bc660cbb7b11f7cfde0f345654c451d7d6e4e1cc6063150b4f2
wallet       = 0:007f71dc28e7578e06bd16bbe15361dddfa56a40222dc4910261e05aa6c14bce
body_hash    = 14580f60e8ac59aa781df507237f422cdef57c9c3d083eaa0b1bfa31d65fbf6e
```

**Example 2 — a different wallet and pair of commitments:**

```text
ml_dsa_hash  = 10ca18156b16ab075748d5c04c8300adb310a5b45a0eae89e8130f9b6b0f5587e7f0a21b7030d1778acd9005681f33c6917ce5c900d3324a6551fd38557d92fd
slh_dsa_hash = 1985754105a0edeb39db987d14555c827ba6b5d0a6fc610efb82d4791b55582a400bdbb6291f75ac5dae155500593aad688ea7200197212a0157f733d8c8a608
wallet       = 0:47caefa86550c7458435fab2a51aaa47cb9c80a9a9cf062ac440d30d3a67c72e
body_hash    = e2182ab64636d6663b97883ea52934e91717aa9a6b5e4b0173ed373d872e738d
```

# Drawbacks

Publication costs a transaction fee. Reusing the same commitments makes accounts linkable, including across networks. Wallets SHOULD explain that privacy trade-off before confirmation. An on-chain record shows which hashes an account emitted; it does not prove possession of the reserve private keys or change the account's spending rules. Someone who compromises the account's current authorization can publish a different pair.

For mnemonic-based wallets, a future hard fork could instead allow recovery without prior publication. The holder would prove in zero knowledge that they know a secret mnemonic root from which the account's historical Ed25519 public key was derived. Knowing only the Ed25519 signing scalar would not suffice. The proof would bind the replacement key to the account and network. This alternative requires the protocol to verify a proof that remains sound against a quantum adversary; Ethereum's draft [EIP-8425](https://eips.ethereum.org/EIPS/eip-8425) explores a similar approach.

# Rationale and alternatives

- **Two commitments.** ML-DSA is lattice-based; SLH-DSA is hash-based. Publishing both leaves a future protocol free to choose. SHA-512 commits to each standard key encoding without putting a 1,312-byte ML-DSA public key or either signature on chain.
- **Self-message.** Existing wallets can already authorize a transfer with a body. A registry would introduce a contract address and rules for updating its state. The self-message instead records exactly what the account emitted and when, using ordinary transaction history.

# Prior art

[TON internal messages](https://docs.ton.org/foundations/messages/internal) provide the sender, destination and body used for recognition. Ethereum's proposed [Post-Quantum Recovery Registry](https://github.com/ethereum/ERCs/pull/2313) also lets accounts publish a commitment ahead of migration, using a registry contract. A TON wallet records its commitments in its own transaction history instead.

# Implementations

[MyTonWallet 26.12.2](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeyBinding.ts#L9-L34) encodes both commitments in an `RSVK` message and [sends it to the wallet's own address](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/global/actions/api/reserveKey.ts#L214-L222). It [checks for a matching publication](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/methods/reserveKeys.ts#L124-L144) using the hash of the message body it built locally.

Toncenter [validates the message body](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/ton-index-worker/tondb-scanner/src/CreatePqKeys.h#L21-L56) and classifies each publication as a [`create_pq_keys` action](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/indexer/indexer/events/mch/specs/create_pq_keys.mch#L5-L27) (“Create post-quantum keys”). Its [`GET /api/v3/walletStates`](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/ton-index-go/main.go#L643-L674) endpoint sets `pq_keys_published` to `true` if the address has published at least one valid pair of commitments on that network. This flag does not say whether the commitments match the wallet's local keys.

# Unresolved questions

A separate TEP on migration would need to answer two questions:

- **Which publications qualify for recovery?** The migration protocol would need to specify any cutoff block, how to resolve conflicting publications, and how to treat accounts without a publication. This proposal gives neither the earliest nor the latest publication precedence.
- **How does a holder use a qualifying publication to recover an account?** The migration protocol would need to specify how the holder reveals the committed public key, which signature scheme it accepts, what challenge the holder signs to prove control for that account and network, how it prevents replay, and how spending authority changes after verification.

# Future possibilities

If a cryptographic weakness is found in ML-DSA-44 or SLH-DSA-SHA2-192s while Ed25519 signatures are still secure, a revision of this standard could replace one or both reserve schemes or add commitments for further schemes. The revision would add a TL-B constructor to `ReserveKeyRecord` with a distinct tag (for example, `0x03`, then `0x04` if another revision is needed). The layout of records tagged `0x02` would remain unchanged.
