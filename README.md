# Triple DES in Python

A from-scratch Python implementation of the Data Encryption Standard (DES) and two-key Triple DES (TDEA), developed as a graduate network-security coursework project. It illustrates Feistel networks, bit permutations, S-box substitution, key scheduling and the encrypt–decrypt–encrypt (EDE) construction.

**Author:** Alireza Kazemifard

## Features

- DES encryption and decryption using 16 Feistel rounds and standard DES tables.
- Two-key TDEA: E(K1), D(K2), E(K1), with the reverse sequence for decryption.
- Eight-byte block processing, ECB mode and PKCS#7-compatible padding.
- Binary-safe core functions and a UTF-8 command-line interface.
- Known-answer tests, input validation and independent OpenSSL comparisons.

**Educational and historical use only.** TDEA is obsolete for new encryption; NIST withdrew SP 800-67 Rev. 2 in January 2024. ECB exposes repeated blocks, and this implementation is neither authenticated nor side-channel hardened. Do not use it to protect real data. Use established authenticated encryption libraries for modern applications.

## Quick start

Python 3.10 or newer; no third-party Python packages are required.

```bash
git clone https://github.com/Alireza-Kazemifard/triple-des-python.git
cd triple-des-python
python triple_des.py encrypt "Hello world" --key1 0123456789abcdef --key2 fedcba9876543210
```

To decrypt, replace `CIPHERTEXT_HEX` with the hexadecimal output:

```bash
python triple_des.py decrypt CIPHERTEXT_HEX --key1 0123456789abcdef --key2 fedcba9876543210
```

Use demonstration keys only; command-line arguments may be recorded in shell history.

## Implementation

The `encrypt_block` and `decrypt_block` functions operate on exactly eight bytes. `encrypt_3des_block` applies EDE with the key sequence K1, K2, K1. Padding is applied and validated once at the outer ECB boundary, not between DES operations. Equivalent keys (ignoring parity bits) are rejected; this is not a comprehensive weak-key screening system.

## Tests and verification

```bash
python -m unittest discover -s tests -v
```

The tests cover standard DES known-answer vectors, two-key EDE, intermediate zero bytes, binary and Persian UTF-8 inputs, multiple lengths, invalid inputs and optional OpenSSL comparisons. The OpenSSL test is skipped if the executable is unavailable.

| Algorithm | Input | Expected ciphertext |
|---|---|---|
| DES | Key `133457799bbcdff1`; plaintext `0123456789abcdef` (hex) | `85e813540f0ab405` |
| Two-key TDEA | Keys `0123456789abcdef` and `fedcba9876543210`; plaintext `01234567` (ASCII) | `3bfd3355a8582f5e` |

## Repository structure

```text
triple_des.py              DES/TDEA implementation and CLI
tests/test_triple_des.py    Algorithm and input-validation tests
TEST_RESULTS.txt            Recorded test output
LICENSE                     MIT software license
```

## References

- [NIST withdrawal notice for SP 800-67 Rev. 2](https://csrc.nist.gov/News/2023/nist-to-withdraw-sp-800-67-rev-2)
- [NIST block cipher techniques](https://csrc.nist.gov/Projects/Block-Cipher-Techniques)

## License

[MIT License](LICENSE).
