# Triple DES in Python (educational)

A graduate network-security coursework project implementing DES from scratch using the original permutation tables, S-boxes and 16 Feistel rounds, with the key rotation schedule corrected to the DES standard. The two-key EDE construction uses K1, K2, K1, with ECB and PKCS#7-compatible 8-byte padding. The revised implementation consolidates three duplicate scripts, corrects the rotation schedule (rounds 7, 9 and 13), and keeps intermediate blocks as bytes. Ciphertexts from the original implementation are not guaranteed to be compatible.

**Historical/educational use only.** TDEA is obsolete for new encryption; NIST withdrew SP 800-67 Rev. 2 in January 2024. ECB reveals repeated blocks; this implementation is unauthenticated and not side-channel hardened. Do not use it to protect real data. Use an established authenticated encryption library (e.g., AES-GCM) for new applications.

## Run
Python 3.10+; no third-party Python dependencies.

```bash
python triple_des.py encrypt "Hello world" --key1 0123456789abcdef --key2 fedcba9876543210
python triple_des.py decrypt <ciphertext_hex> --key1 0123456789abcdef --key2 fedcba9876543210
python -m unittest discover -s tests -v
```
Replace `<ciphertext_hex>` with the first command's output; use demo keys only (command-line arguments may enter shell history).

## Design
`encrypt_block` / `decrypt_block` implement DES on exactly 8 bytes. `encrypt_3des_block` performs E(K1), D(K2), E(K1); decryption reverses those operations. ECB wrappers add and validate padding once, at the outer boundary only. UTF-8 is handled at the CLI boundary. Equivalent keys ignoring parity are rejected; this is not a complete weak-key screening system.

## Verification
- DES known-answer vector: key `133457799bbcdff1`, plaintext `0123456789abcdef`, ciphertext `85e813540f0ab405`.
- Two-key OpenSSL EDE comparison: plaintext ASCII `01234567`, keys above, ciphertext `3bfd3355a8582f5e`.
- Tests cover empty input, binary/zero bytes, Persian UTF-8, multiple lengths, malformed padding, equivalent keys, and optional OpenSSL comparisons.

## References
- [NIST withdrawal notice for SP 800-67 Rev. 2](https://csrc.nist.gov/News/2023/nist-to-withdraw-sp-800-67-rev-2).
- [NIST block cipher techniques](https://csrc.nist.gov/Projects/Block-Cipher-Techniques).

Original coursework: Alireza Kazemifard. Review/refactor: assisted by ChatGPT; no security certification is claimed. Choose a license after confirming rights to the original source.
