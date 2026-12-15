- **TEP**: [0](https://github.com/ton-blockchain/TEPs/pull/0)
- **title**: Post-Quantum Key Derivation for TON Wallets
- **status**: Draft
- **type**: Core
- **authors**: [Victor S.](https://github.com/1IxI1)
- **created**: 11.12.2026
- **replaces**: -
- **replaced by**: -

# Summary

This proposal defines how to derive post-quantum key pairs from native TON and BIP-39 mnemonics. The scheme identifier determines the PBKDF2 salt; the scheme specifies the seed length and how to generate the key pair. The first two schemes are **ML-DSA-44** and **SLH-DSA-SHA2-192s**.

# Motivation

A mnemonic backs up the keys of a wallet only if another implementation can reproduce them. Two libraries can both implement ML-DSA-44 correctly and still produce different keys from the same words: one might start from the Ed25519 secret, the other from the mnemonic root. This document fixes the input and each step through key generation.

# Guide

Start with the 64-byte root for the chosen mnemonic scheme. For ML-DSA-44, use the root as the PBKDF2 password, `TON ML-DSA-44 seed` as the salt, and request 32 bytes. Supply those bytes directly to ML-DSA-44 key generation. For SLH-DSA-SHA2-192s, start again from the same root, using the salt and length for that scheme.

# Specification

> The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## Mnemonic root

Use the scheme under which the wallet is created or restored. For ambiguous imports, follow [TEP-3 §8](./0003-wallets.md#8-wallet-import-mnemonic-scheme-detection). In both cases `root` is the 64 **raw bytes** below:

- **Native TON (TEP-3 §3.2, 24 words):** use TON `mnemonicToEntropy`, i.e. `HMAC-SHA512(key = UTF8(canonical lowercase words joined by one ASCII space), data = UTF8(mnemonic password))`. An absent password is the empty byte string. Take this result **before** the `TON default seed` step. Native Ed25519 derivation continues to use `TON default seed`.
- **Multichain (TEP-3 §3.1, 12 or 24 words):** use the [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) seed, i.e. `PBKDF2-HMAC-SHA512(UTF8(NFKD(sentence)), UTF8("mnemonic" + NFKD(passphrase)), 2048, 64)`. An absent passphrase is empty. Take this seed **before** SLIP-0010 or any account path, including `m/44'/607'/{i}'`.

The mnemonic password or passphrase is the one belonging to the backup, not the app unlock password. An implementation without the correct root MUST NOT substitute an Ed25519 secret or child seed. This derivation does not apply to a TEP-3 §3.3 rotation account: wallets MUST NOT use the joined phrase or either 12-word half to derive keys for such an account.

## Scheme-specific seed

For a supported scheme, let `scheme` be its canonical, case-sensitive identifier and `L` its specified seed length in **bytes**:

```text
salt = UTF8("TON " + scheme + " seed")
seed = PBKDF2-HMAC-SHA512(password = root, salt = salt, iterations = 100000, dkLen = L)
```

The two literal spaces are each one byte `0x20`. The salt has no quotes, braces, length prefix, terminating NUL or newline. Wallets MUST use the identifier as specified, without substituting a library alias or changing its case. No network, wallet address, subwallet ID or account index enters the derivation. For a given root and scheme, all accounts therefore derive the same key.

| Canonical identifier (`scheme`) | Exact salt | `L` | Use of the seed |
| --- | --- | ---: | --- |
| `ML-DSA-44` | `TON ML-DSA-44 seed` | 32 | Pass the entire seed as `ξ` to `ML-DSA.KeyGen_internal` with the ML-DSA-44 parameters ([FIPS 204](https://doi.org/10.6028/NIST.FIPS.204)). |
| `SLH-DSA-SHA2-192s` | `TON SLH-DSA-SHA2-192s seed` | 72 | Take bytes `[0:24]` as `SK.seed`, `[24:48]` as `SK.prf`, `[48:72]` as `PK.seed`, in that order. Pass them to `slh_keygen_internal` with the SHA2-192s parameters ([FIPS 205](https://doi.org/10.6028/NIST.FIPS.205)). |

## Adding schemes

A new TEP or other standard MAY define one or more additional schemes. Wallets MAY also define one or more additional schemes in their own documentation without a new TEP or an amendment to this one.

In either case, the specification or wallet documentation MUST give, for each scheme, a unique ASCII identifier, the complete parameter set, `L`, the deterministic mapping from those `L` bytes to the key pair, the public-key encoding, and an interoperability vector.

The resulting salts MUST be distinct from each other and MUST NOT reuse any existing TON derivation salt. Changing the seed length or the mapping from seed to public key requires a new identifier: PBKDF2 outputs of different lengths under the same salt share a prefix. A wallet MUST treat a scheme it does not implement as unsupported rather than guessing these parameters.

This rule covers keys that can safely be restored from a fixed seed alone. It does not cover stateful signatures such as XMSS: restoring the initial secret without the signing state can reuse a one-time key.

## Interoperability vectors

These are **public test mnemonics** with empty mnemonic passwords/passphrases. All outputs below are hexadecimal. `ml_pk_sha512` and `slh_pk_sha512` are checksums of the raw encoded public keys so implementations can check key generation without printing a 1,312-byte key. They are not inputs to derivation.

**Native TON:** `century property cereal retire proud umbrella combine pretty shop obscure tired once proof brave little siren ritual mass float ahead border shadow piano snap`

```text
root          = 97933da2a42e6005e176f0b5ecc3814b4a8c474c76ba305a2ea4d661c3d0c9a5ac38dc3b7b2d875387017ff73a577f67ca9ebd53c5580049c6f36b822825908b
ml_seed       = fc1fdfd73ab09b643e631b6f12f417a272d2d35f2ed90e84f5ca79807b2f923d
slh_seed      = 7971c95c783e7905d18fe51f0106ca50f6bdf59cd87248d471fb898b65328772f8913021d406ed7d74a9cc9d004901d7bd637cf1dc5e501f89e993016298672413f6030142ee5486
ml_pk_sha512  = 00342a64d9a6ca60c905b85054d21fbb9aefc1739d5d30e30de438480b4aea914631789af8f8ce3406aed9b9f50a0cc13d09806e267e00517058b95a99d264bc
slh_pk_sha512 = 8e060ed8829e43ff0d7c3abd893fce1c5bac36f36ea473a4ef4932955203339f891d8d6e23791bc660cbb7b11f7cfde0f345654c451d7d6e4e1cc6063150b4f2
```

**BIP-39:** `abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about`

```text
root          = 5eb00bbddcf069084889a8ab9155568165f5c453ccb85e70811aaed6f6da5fc19a5ac40b389cd370d086206dec8aa6c43daea6690f20ad3d8d48b2d2ce9e38e4
ml_seed       = 878557e903aa7a036c87f4e711c82c01d6ed01bcba19614756756e30c14a8e0e
slh_seed      = 737f7c17728b93f2ef656f93a02b0dadc12bc93cedc41a5f07f89a720405e5a7f287009bed2207cb62a660f7b90bd14f46ee86285b44bf222949bd8b9b9ab4eb93d4db7d37089e49
ml_pk_sha512  = 10ca18156b16ab075748d5c04c8300adb310a5b45a0eae89e8130f9b6b0f5587e7f0a21b7030d1778acd9005681f33c6917ce5c900d3324a6551fd38557d92fd
slh_pk_sha512 = 1985754105a0edeb39db987d14555c827ba6b5d0a6fc610efb82d4791b55582a400bdbb6291f75ac5dae155500593aad688ea7200197212a0157f733d8c8a608
```

# Drawbacks

Reusing a key across accounts makes those accounts linkable if they expose the key or its hash. The derived keys inherit the entropy and secrecy of the original backup. A longer seed or a larger public key cannot repair a disclosed or weak mnemonic.

# Rationale and alternatives

Deriving from the mnemonic root gives one key pair per scheme across wallet versions, networks and accounts. Including an account index instead would give independent keys per account and require that index to reproduce a particular key. The scheme-specific salt separates keys while retaining the PBKDF2 primitive already used by native TON wallets.

# Prior art

[TEP-3](./0003-wallets.md) and [TON wallet mnemonics](https://docs.ton.org/contracts/standard/wallets/mnemonics) describe the two input schemes. Ethereum's draft [ERC-8499](https://ercs.ethereum.org/ERCS/erc-8499) also derives hash-based keys from a BIP-39 seed before elliptic-curve derivation, but uses HKDF and includes an account index. Its keys are not interchangeable with these.

# Implementations

[`@ton/crypto` 4.0.0](https://github.com/ton-org/ton-crypto/releases/tag/v4.0.0) implements [seed derivation](https://github.com/ton-org/ton-crypto/blob/v4.0.0/src/mnemonic/mnemonic.ts#L131-L156) and [public-key generation](https://github.com/ton-org/ton-crypto/blob/v4.0.0/post-quantum.mjs#L1-L37) for both schemes. `deriveMlDsa44Seed` and `deriveSlhDsaSha2_192sSeed` take the 64-byte mnemonic root as input.

[MyTonWallet 26.12.2](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeys.ts#L20-L51) uses `@ton/crypto` to derive both public keys from either a native TON mnemonic or a BIP-39 seed. Its [native TON test](https://github.com/mytonwallet-org/mytonwallet/blob/v26.12.2/src/api/chains/ton/reserveKeys.test.ts#L15-L20) reproduces both public-key hashes in the first vector above.

# Unresolved questions

None for the two specified schemes.

# Future possibilities

Additional schemes can follow the same derivation rule by specifying the parameters and test vector described in [Adding schemes](#adding-schemes).
