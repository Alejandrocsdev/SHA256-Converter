# SHA-256 Converter

A simple, educational implementation of the SHA-256 hashing algorithm built from scratch.

This project was created as a learning exercise during the early stages of studying programming.  
Instead of relying on built‑in libraries (such as Node.js `crypto`), the algorithm was implemented manually to understand how SHA‑256 works internally.

---

## 🖼️ Preview

![SHA-256 Converter Preview](./assets/preview.png)

---

## ✨ Features

- Pure SHA‑256 implementation written from scratch
- No external cryptographic libraries required
- Converts any input text into its SHA‑256 hash
- Deterministic and standards‑compliant output
- Educational reference for how SHA‑256 operates internally

---

## 📖 About SHA‑256

SHA‑256 (Secure Hash Algorithm 256‑bit) is a cryptographic hash function designed by the NSA and standardized by NIST.

Key properties:

- Produces a fixed 256‑bit (64 hex characters) output
- One‑way function (cannot be reversed)
- Collision resistant (extremely hard to find two inputs with the same hash)
- Widely used in security, authentication, and blockchain systems

---

## 🎯 Purpose of This Project

While modern environments provide ready‑to‑use hashing utilities, this project focuses on:

- Understanding the internal mechanics of SHA‑256
- Implementing bitwise operations manually
- Learning message padding, chunk processing, and compression functions
- Demonstrating algorithmic thinking in cryptography

This implementation is intended for **educational purposes**, not production security use.

---

## 🚀 Usage

1. Enter any text input
2. Click convert (or trigger the hashing function)
3. The SHA‑256 hash will be displayed

Example:

Input:
```
hello world
```

Output:
```
b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9
```

---

## ⚠️ Disclaimer

This implementation is designed for learning and demonstration.

For real‑world applications, always use well‑tested cryptographic libraries such as:

- Node.js `crypto`
- OpenSSL
- Web Crypto API
- Other audited libraries

---

## 📜 License

MIT License (or your chosen license)

---

## 🙌 Acknowledgment

This project represents an early milestone in learning programming and cryptographic algorithms, demonstrating how complex standards can be translated into working code through study and experimentation.
