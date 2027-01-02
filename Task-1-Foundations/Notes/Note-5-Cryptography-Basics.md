
# Cryptography Basics

> **ApexPlanet Cybersecurity & Ethical Hacking Internship — Task 1 (Step 5)**

## 1. Symmetric vs Asymmetric Encryption
Encryption scrambles readable data (**plaintext**) into unreadable data (**ciphertext**) using a key.

| Feature | Symmetric Encryption | Asymmetric Encryption |
| :--- | :--- | :--- |
| **Keys Used** | **1 shared key** (same key locks & unlocks) | **2 keys** (**Public Key** locks, **Private Key** unlocks) |
| **Speed** | Very fast | Slower (more math) |
| **Main Risk** | Sharing the secret key safely | Protecting the private key |
| **Best For** | Encrypting large files and data | Key exchange, digital signatures, identity checks |
| **Common Algorithms** | AES, DES, 3DES | RSA, ECC |

---

## 2. Hashing (MD5 & SHA-256)
Hashing converts any text or file into a **fixed-length fingerprint (hash/digest)**. It is **one-way**—you cannot decrypt a hash back into the original text. Used to check file **integrity** and store passwords safely.

| Algorithm | Output Length | Status | Notes |
| :--- | :---: | :--- | :--- |
| **MD5** | 128-bit (32 hex chars) | **Insecure** | Vulnerable to collisions (two different inputs producing the same hash). Use only for basic learning. |
| **SHA-256** | 256-bit (64 hex chars) | **Secure** | Industry standard for file verification, digital signatures, and modern security systems. |

---

## 3. Digital Certificates & SSL/TLS
- **Digital Certificate:** An electronic ID card (standard: **X.509**) issued by a trusted **Certificate Authority (CA)** that proves a website owns its public key and is genuine (e.g., `apexplanet.in`).
- **SSL/TLS:** Security protocols that use certificates and encryption to protect data moving across a network (SSL is deprecated; modern websites use **TLS 1.2 / TLS 1.3**).
- **How HTTPS works:**
  1. Browser connects to a website over port `443`.
  2. Server sends its **Digital Certificate** (with its public key).
  3. Browser verifies the certificate with the trusted **CA**.
  4. Both sides agree on a temporary **symmetric session key** and encrypt all traffic.
