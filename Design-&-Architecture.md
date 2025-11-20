#Key derivation and encryption flow:
* Two parties perform X25519 key exchange to obtain a shared secret.
* (Optionally) Use a post-quantum KEM to further harden the key material.
* Use HKDF to derive a symmetric key from the shared secret(s).
* Encrypt the data payload using AES-256-GCM for confidentiality and authenticity.

#Why hybrid?
By combining a classical elliptic-curve method (X25519) with optional quantum-safe KEMs, OMEGA aims to remain secure both now (against classical adversaries) and in the future (against quantum-capable adversaries).

#Integration goals:
Lightweight: minimal dependencies (Python 3.8+, cryptography library, optional PQ KEM backend) 
* Auditable / transparent: simpler stack allows easier review and validation.
* Easy to integrate into new or existing projects.