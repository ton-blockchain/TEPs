- **TEP**: [911](https://github.com/ton-blockchain/TEPs/pull/622)
- **title**: Post-Quantum Backup Commitments for TON Wallets
- **status**: Active
- **type**: Core
- **authors**: [Victor S.](https://github.com/1IxI1)
- **created**: 11.12.2026
- **replaces**: -
- **replaced by**: -

# Summary

A TON wallet can prepare for a possible future compromise of Ed25519 by deriving two reserve key pairs from its existing mnemonic and sending an internal message to itself. The message records the SHA-512 hashes of the **ML-DSA-44** and **SLH-DSA-SHA2-192s** public keys.

A future recovery protocol could use these commitments. This proposal does not define such a protocol, guarantee recovery, or prescribe the signature schemes or key derivation methods that future TON wallets will use.

# Motivation

If quantum computers make Ed25519 signatures forgeable, an attacker could sign a recovery request just as the owner could. A commitment recorded *before* that point gives a future recovery protocol a way to check a reserve public key against the account's history.

The owner should be able to reproduce the reserve keys in another wallet app without saving a second recovery phrase. That requires both apps to start from the same mnemonic root and generate the same keys. Wallets and indexers also need to agree on which bytes to hash and what counts as a publication.

# Guide

1. Use the existing mnemonic of the selected account to derive both reserve key pairs.
2. Hash each public key with SHA-512.
3. Encode both hashes, the account address and the network ID in an `RSVK` message body.
4. Show the account, network, attached amount and estimated fee. Ask the user to confirm.
5. Send the message from the selected account to itself.
6. Find the outgoing message in the account's history and check that both commitments match the keys derived locally.

Each account publishes separately, even when several accounts share a mnemonic. An explorer can recognize a publication from the outgoing message alone, but it cannot tell which mnemonic, if any, produced the keys.

# Specification

> The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Derive reserve keys

The following derivation rules apply only to the reserve keys used by this backup mechanism. A wallet creating a backup from a mnemonic MUST derive both reserve key pairs as specified in this section.

### 1.1. Mnemonic root

Compute `root` as 64 raw bytes using the mnemonic scheme under which the account was created or restored. For ambiguous imports, follow [TEP-3 §8](./0003-wallets.md#8-wallet-import-mnemonic-scheme-detection).

- **Native TON (TEP-3 §3.2, 24 words):** use TON `mnemonicToEntropy`, i.e. `HMAC-SHA512(key = UTF8(canonical lowercase words joined by one ASCII space), data = UTF8(mnemonic password))`. An absent password is the empty byte string. Take this result **before** the `TON default seed` step used for Ed25519.
- **Multichain (TEP-3 §3.1, 12 or 24 words):** use the [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) seed, i.e. `PBKDF2-HMAC-SHA512(UTF8(NFKD(sentence)), UTF8("mnemonic" + NFKD(passphrase)), 2048, 64)`. An absent passphrase is empty. Take this seed **before** SLIP-0010 or any account path, including `m/44'/607'/{i}'`.

The mnemonic password or passphrase belongs to the original backup and is distinct from the app unlock password. A wallet MUST NOT substitute an Ed25519 secret or child seed for `root`.

This backup mechanism excludes [TEP-3 §3.3 rotation accounts](./0003-wallets.md#33-rotation-mnemonic). Wallets MUST NOT use the joined phrase or either 12-word half to derive reserve keys for such an account.

### 1.2. Reserve key generation

Derive each seed independently from the same `root`, using the same `suffix` for both schemes.

For native TON, `suffix` is the empty string.

For BIP-39, wallets SHOULD use an account-specific `suffix` consisting of one ASCII space (`0x20`) followed by `m/44'/607'/{i}'`, where `{i}` is the TON account index in decimal without leading zeros, starting at `0`.

Wallets MAY instead use an empty `suffix` if account separation is not required. In this case, accounts sharing the same mnemonic root derive identical reserve keys, making their publications linkable.

```text
ml_seed  = PBKDF2-HMAC-SHA512(root, UTF8("TON ML-DSA-44 seed" + suffix), 100000, 32)
slh_seed = PBKDF2-HMAC-SHA512(root, UTF8("TON SLH-DSA-SHA2-192s seed" + suffix), 100000, 72)
```

The arguments are the password, salt, iteration count and output length in bytes. Use the exact case-sensitive salts shown, with one ASCII space (`0x20`) between words and no double quotes, terminating NUL or newline.

- **ML-DSA-44:** pass all 32 bytes of `ml_seed` as `ξ` to `ML-DSA.KeyGen_internal` with the ML-DSA-44 parameters ([FIPS 204](https://doi.org/10.6028/NIST.FIPS.204)).
- **SLH-DSA-SHA2-192s:** split `slh_seed` into three consecutive 24-byte strings: `SK.seed`, `SK.prf`, `PK.seed`, in that order. Pass them to `slh_keygen_internal` with the SHA2-192s parameters ([FIPS 205](https://doi.org/10.6028/NIST.FIPS.205)).

The network, wallet address and subwallet ID do not enter the derivation.

## 2. Compute the commitments

Compute one commitment for each public key:

- **ML-DSA-44:** `ml_pk_sha512 = SHA-512(pk)`, where `pk` is the 1,312-byte encoded public key defined by FIPS 204.
- **SLH-DSA-SHA2-192s:** `slh_pk_sha512 = SHA-512(PK.seed || PK.root)`, where `||` denotes concatenation and the input is the 48-byte public key defined by FIPS 205.

Hash the raw bytes, not a text encoding, DER wrapper, cell, or BoC. Store all 64 digest bytes in their original order, including leading zeroes.

## 3. Encode the backup message

```tlb
reserve_keys#5253564b record:ReserveKeyRecord = InternalMsgBody;
reserve_key_record#02 network_global_id:int32 wallet:MsgAddressInt
  ml_dsa:MlDsa44Commitment slh_dsa:^SlhDsaSha2_192sCommitment = ReserveKeyRecord;
ml_dsa_44_sha512#01 public_key_hash:bits512 = MlDsa44Commitment;
slh_dsa_sha2_192s_sha512#02 public_key_hash:bits512 = SlhDsaSha2_192sCommitment;
```

The message body starts with the 32-bit opcode `0x5253564b` (ASCII `RSVK`, short for “reserve keys”), followed by the fixed 8-bit record tag `0x02`. `network_global_id` is the signed global ID of the chain on which the message is emitted (`-239` for mainnet, `-3` for testnet). `wallet` MUST be `addr_std` without anycast.

Store `ml_pk_sha512` in `ml_dsa.public_key_hash` and `slh_pk_sha512` in `slh_dsa.public_key_hash`. Both cells MUST be ordinary and contain exactly the tags and fields shown: the root has 859 bits and one reference; the leaf has 520 bits and no references. There is no query ID or signature in the body.

## 4. Publish and recognize the record

A wallet app MUST obtain explicit user confirmation before publishing and SHOULD show the selected account, network, attached amount and estimated fee before confirmation. It MUST use the wallet's ordinary authorization to send an internal message **from the selected account to itself**. Neither a registry contract nor a separate signature over the record is required.

The recommended transfer amount is **0.001 GRAM (1,000,000 nanograms)**. The network fee is separate. A wallet MAY send **1 nanogram** instead. With only 1 nanogram available for gas, the receiving transaction may skip its compute phase (`no_gas`). The outgoing message still publishes the commitments, but indexers that treat the failed receive as a failed action trace may omit the publication from account history.

A wallet MAY send the self-message with either `bounce = false` or `bounce = true`, although `bounce = false` is RECOMMENDED.

A reader MUST count a publication only when all of the following hold:

1. The wallet transaction actually emitted the internal message on chain. A signed request, an estimate, or a skipped send action (in the [action phase](https://docs.ton.org/foundations/whitepapers/tblkch#425-phases-of-an-ordinary-transaction)) is insufficient.
2. The message has `bounced = false`, regardless of its `bounce` flag, and `source = destination = body.wallet`, comparing workchain and account ID.
3. The complete body matches §3 and `network_global_id` matches the independently known network of that transaction.

The amount and the receiving transaction's compute result are **not** validity conditions. The outgoing and incoming sides represent one publication. A wallet reporting *your reserve keys are published* SHOULD additionally check that both commitments in the same record match the hashes of its locally derived public keys.

## 5. Interoperability vectors

These **public test mnemonics** use an empty mnemonic password or passphrase. For each example, derive the seeds and keys (§1), hash the public keys (§2) and encode the commitments with the supplied `wallet` and `network_global_id` (§3). All byte strings below are hexadecimal. `body_hash` is the TON representation hash of the root cell, not a hash of the serialized BoC.

### 5.1. Native TON

The first byte of `ml_pk_sha512` is `00` and must be preserved.

```text
mnemonic          = century property cereal retire proud umbrella combine pretty shop obscure tired once proof brave little siren ritual mass float ahead border shadow piano snap
root              = 97933da2a42e6005e176f0b5ecc3814b4a8c474c76ba305a2ea4d661c3d0c9a5ac38dc3b7b2d875387017ff73a577f67ca9ebd53c5580049c6f36b822825908b
ml_seed           = fc1fdfd73ab09b643e631b6f12f417a272d2d35f2ed90e84f5ca79807b2f923d
slh_seed          = 7971c95c783e7905d18fe51f0106ca50f6bdf59cd87248d471fb898b65328772f8913021d406ed7d74a9cc9d004901d7bd637cf1dc5e501f89e993016298672413f6030142ee5486
ml_pk_sha512      = 00342a64d9a6ca60c905b85054d21fbb9aefc1739d5d30e30de438480b4aea914631789af8f8ce3406aed9b9f50a0cc13d09806e267e00517058b95a99d264bc
slh_pk_sha512     = 8e060ed8829e43ff0d7c3abd893fce1c5bac36f36ea473a4ef4932955203339f891d8d6e23791bc660cbb7b11f7cfde0f345654c451d7d6e4e1cc6063150b4f2
wallet            = 0:007f71dc28e7578e06bd16bbe15361dddfa56a40222dc4910261e05aa6c14bce
network_global_id = -239
body_hash         = 14580f60e8ac59aa781df507237f422cdef57c9c3d083eaa0b1bfa31d65fbf6e
```

### 5.2. BIP-39

This example uses the recommended account-specific suffix for index `0`.

```text
mnemonic          = abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about
root              = 5eb00bbddcf069084889a8ab9155568165f5c453ccb85e70811aaed6f6da5fc19a5ac40b389cd370d086206dec8aa6c43daea6690f20ad3d8d48b2d2ce9e38e4
account_index     = 0
ml_seed           = eda6003fa32c434983f22087f31b86e91380e54e18b29614fa3f180f6a7e95d1
slh_seed          = b338f43b00d2e618a4b98af1a362339043c1167656032e366232be894049c5d6f8e49c63f19d12a6105ecaa9b3f07a278710d327a413b100ccc8c4c8e9c67b0d2a4ff839834b55d6
ml_pk_sha512      = 7e75f3e9909dff13ab44cc251ca52dc69e6eac500bd38dc4295244af6046ce6f42fba9d9972d47dbbc716c6af730b2f3c2cf6f994470e07d3f9355f14abbe98d
slh_pk_sha512     = ebde6732769a82e5269a38ea0facad4a6813aac5f498a58cabba440a792c50e6c559b1441e4c897073b3203a87570a23d45253e655a27a718c5083a10d6ca300
wallet            = 0:47caefa86550c7458435fab2a51aaa47cb9c80a9a9cf062ac440d30d3a67c72e
network_global_id = -239
body_hash         = 2d56c46b6cb090f8521274bab64442a026749696ae40cc7088b1153f42a8c8be
```

# Drawbacks

Publication costs a transaction fee. Reusing the same commitments makes accounts linkable, including across networks. Wallets SHOULD explain that privacy trade-off before confirmation.

The reserve keys inherit the entropy and secrecy of the original backup. Anyone who obtains the mnemonic and any required password or passphrase can derive the same keys. The published hashes cannot restore a lost mnemonic.

An on-chain record shows which hashes an account emitted. It does not prove possession of the reserve private keys or change the account's spending rules. Someone who compromises the account's current authorization can publish a different pair.

# Rationale and alternatives

- **Existing mnemonic.** Deriving from the root lets the owner reproduce both keys from the existing backup across wallet versions. For BIP-39, the recommended suffix separates reserve keys by account.
- **Separate salts.** Reusing the same PBKDF2 salt with the same root and iteration count would make the 32-byte seed a prefix of the 72-byte seed. The two salts also differ from `TON default seed`.
- **Two commitments.** ML-DSA is lattice-based; SLH-DSA is hash-based. Publishing both leaves a future protocol free to choose. SHA-512 commits to each standard key encoding without putting a 1,312-byte ML-DSA public key or either signature on chain.
- **Self-message.** Existing wallets can already authorize a transfer with a body. A registry would introduce a contract address and rules for updating its state. The self-message instead records exactly what the account emitted and when, using ordinary transaction history.

For mnemonic-based wallets, a future hard fork could instead allow recovery without prior publication. The holder would prove in zero knowledge that they know a secret mnemonic root from which the account's historical Ed25519 public key was derived. Knowing only the Ed25519 signing scalar would not suffice. The proof would bind the replacement key to the account and network. This alternative requires the protocol to verify a proof that remains sound against a quantum adversary; Ethereum's draft [EIP-8425](https://eips.ethereum.org/EIPS/eip-8425) explores a similar approach.

# Prior art

[TEP-3](./0003-wallets.md) and [TON wallet mnemonics](https://docs.ton.org/contracts/standard/wallets/mnemonics) describe the two input schemes. Ethereum's draft [ERC-8499](https://ercs.ethereum.org/ERCS/erc-8499) also derives hash-based keys from a BIP-39 seed before elliptic-curve derivation, but uses HKDF instead of PBKDF2. Its keys are not interchangeable with these.

[TON internal messages](https://docs.ton.org/foundations/messages/internal) provide the sender, destination and body used for recognition. Ethereum's proposed [Post-Quantum Recovery Registry](https://github.com/ethereum/ERCs/pull/2313) also lets accounts publish a commitment ahead of migration, using a registry contract. A TON wallet records its commitments in its own transaction history instead.

# Implementations

[`@ton/crypto` 4.0.1](https://github.com/ton-org/ton-crypto/releases/tag/v4.0.1) implements [seed derivation](https://github.com/ton-org/ton-crypto/blob/v4.0.1/src/mnemonic/mnemonic.ts#L131-L156) and [public-key generation](https://github.com/ton-org/ton-crypto/blob/v4.0.1/post-quantum.mjs#L1-L37) for both schemes. `deriveMlDsa44Seed` and `deriveSlhDsaSha2_192sSeed` take the 64-byte mnemonic root as input.

[MyTonWallet 26.12.2](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeys.ts#L20-L51) derives both public keys, [encodes the commitments](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeyBinding.ts#L9-L34) and [sends the message to the wallet's own address](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/global/actions/api/reserveKey.ts#L214-L222). It [checks for a matching publication](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/methods/reserveKeys.ts#L124-L144) using the hash of the message body it built locally. Its [native TON test](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeys.test.ts#L8-L28) reproduces the commitments and body hash in §5.1.

Toncenter [validates the message body](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/ton-index-worker/tondb-scanner/src/CreatePqKeys.h#L21-L56) and classifies each publication as a [`create_pq_keys` action](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/indexer/indexer/events/mch/specs/create_pq_keys.mch#L5-L27) (“Create post-quantum keys”). Its [`GET /api/v3/walletStates`](https://github.com/toncenter/ton-indexer/blob/d7720fc770cf8e428eda9042f53afaa9dfc0ceca/ton-index-go/main.go#L643-L674) endpoint sets `pq_keys_published` to `true` if the address has published at least one valid pair of commitments on that network. This flag does not say whether the commitments match the wallet's local keys.

# Unresolved questions

A separate TEP on migration would need to answer two questions:

- **Which publications qualify for recovery?** The migration protocol would need to specify any cutoff block, how to resolve conflicting publications, and how to treat accounts without a publication. This proposal gives neither the earliest nor the latest publication precedence.
- **How does a holder use a qualifying publication to recover an account?** The migration protocol would need to specify how the holder reveals the committed public key, which signature scheme it accepts, what challenge the holder signs to prove control for that account and network, how it prevents replay, and how spending authority changes after verification.

# Future possibilities

If a cryptographic weakness is found in ML-DSA-44 or SLH-DSA-SHA2-192s while Ed25519 signatures are still secure, a revision of this standard could replace one or both reserve schemes or add commitments for further schemes. The revision would add a TL-B constructor to `ReserveKeyRecord` with a distinct tag (for example, `0x03`, then `0x04` if another revision is needed). The layout of records tagged `0x02` would remain unchanged.
