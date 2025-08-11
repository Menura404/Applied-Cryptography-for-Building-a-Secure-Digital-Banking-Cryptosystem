# Applied-Cryptography-for-Building-a-Secure-Digital-Banking-Cryptosystem
Developed a hybrid cryptographic system for a simulated digital banking environment, integrating custom symmetric ciphers, a bespoke PRNG, RSA-based key exchange, a custom hash function, and digital signatures to ensure data confidentiality, integrity, and authenticity.

This repository showcases my ability to **design, implement, and evaluate** cryptographic mechanisms while comparing them against industry standards like **AES** and **SHA**.

## Features
### **Part 1 – Symmetric Cryptography**
- **Custom PRNG** for key material generation.
- **Stream Cipher** implementation using PRNG output.
- **Block Cipher** with:
  - Substitution
  - Permutation
  - Key Addition
  - Multi-round encryption

### **Part 2 – Asymmetric Cryptography & Integrity**
- **RSA** implementation for secure symmetric key exchange.
- **Custom Hash Function** for message integrity.
- **Digital Signature** scheme for authenticity verification.
- Comparative security analysis vs. AES, DES, and SHA families.

## Skills Demonstrated
- Cryptographic Algorithm Design (**Stream & Block Ciphers, PRNGs**)
- RSA Key Generation & Asymmetric Encryption
- Hash Function Design & Security Evaluation
- Digital Signatures & Message Authentication
- Hybrid Cryptosystem Development (**Symmetric + Asymmetric**)
- Comparative Cryptography Analysis
- **Python Programming** for Cryptographic Applications
- Technical Documentation & Critical Reflection

📦 applied-cryptography-secure-banking
┣ 📜 README.md # Project documentation
┣ 📜 LICENSE # License file
┣ 📂 part1_symmetric
┃ ┣ 📜 prng.py # Custom PRNG implementation
┃ ┣ 📜 stream_cipher.py # Stream cipher encryption/decryption
┃ ┣ 📜 block_cipher.py # Block cipher implementation
┃ ┗ 📜 test_symmetric.py # Unit tests for Part 1
┣ 📂 part2_asymmetric
┃ ┣ 📜 rsa_keygen.py # RSA key generation
┃ ┣ 📜 rsa_encrypt.py # RSA encryption/decryption
┃ ┣ 📜 custom_hash.py # Custom hashing algorithm
┃ ┣ 📜 digital_signature.py # Digital signature creation/verification
┃ ┗ 📜 test_asymmetric.py # Unit tests for Part 2
┣ 📂 analysis
┃ ┣ 📜 security_analysis.md # Strengths & weaknesses vs. industry standards
┃ ┗ 📜 performance_metrics.csv # Benchmark results
┗ 📂 docs
┗ 📜 report.pdf # Final academic report


 **Author: P.M.Menura Binath**  
