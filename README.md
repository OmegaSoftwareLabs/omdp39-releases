# OMDP39 Public Release Repository (`omdp39-releases`)

Welcome to the official, public release and verification repository for **OMDP39** (OmegaShares), managed by **OmegaSoftwareLabs**.

---

## 💡 What is OMDP39?

**OMDP39** is a secure, decentralized cryptographic tool implementing **Shamir's Secret Sharing** scheme over the prime field **GF(211)**. It is custom-tailored to securely split standard **BIP39 mnemonics** (12, 15, 18, 21, or 24 words) into multiple distinct recovery shares. 

With OMDP39:
- You can split your mnemonic into $n$ shares with a recovery threshold of $t$.
- Any $t$ of those shares are mathematically sufficient to reconstruct the original mnemonic.
- Having fewer than $t$ shares yields **exactly zero information** about the secret.
- The system incorporates error detection via custom truncated HMAC-SHA256 checksums to prevent input errors.

---

## 🔒 Repository Architecture & Privacy Model

To maximize security and protect key internal logic:
1. **Private Main Go Repository**: All Go source files, WASM compiler scripts, web user interfaces, and development history remain in a **strict private repository** at OmegaSoftwareLabs.
2. **Public Release Repository (`omdp39-releases`)**: This repository serves as our **independent public verification channel**. It does *not* contain the private Go source code, but hosts signed release artifacts, verification signatures, checksums, and test vectors.
3. **Private Key Protection**: The private signing key (`omdp39-release-signing.key`) is **never published, committed, or uploaded** to GitHub. It remains securely offline under lock and key. Only the corresponding public signing key is made available here.

---

## 📥 Downloading the Offline Tool

For optimal security, **never execute secret splits or reconstructions on a device connected to the Internet.**

- **Latest Stable Standalone Tool**: [downloads/omdp39-tool-v1.0.17-offline.html](downloads/omdp39-tool-v1.0.17-offline.html)
- **SHA-256 Checksum**: [downloads/omdp39-tool-v1.0.17-offline.sha256.txt](downloads/omdp39-tool-v1.0.17-offline.sha256.txt)
- **Minisign Cryptographic Signature**: [downloads/omdp39-tool-v1.0.17-offline.html.minisig](downloads/omdp39-tool-v1.0.17-offline.html.minisig)
- **Public Signing Key**: [omdp39-release-signing.pub](omdp39-release-signing.pub)

---

## 🛠️ Verification Instructions

External auditors, developers, and security-conscious users can verify the integrity and authenticity of the offline HTML tool using standard hash checks and `minisign`.

For detailed step-by-step terminal commands across macOS, Linux, and Windows, please see **[VERIFY.md](VERIFY.md)**.

---

## 📂 Directory Layout

```
omdp39-releases/
├── downloads/                  # Official signed release downloads
│   ├── omdp39-tool-v1.0.17-offline.html        # Standalone, completely inlined offline HTML tool
│   ├── omdp39-tool-v1.0.17-offline.sha256.txt  # SHA-256 relative path checksum file
│   └── omdp39-tool-v1.0.17-offline.html.minisig # Minisign cryptographic signature
├── test-vectors/               # Standard protocol test vectors for developers
│   ├── base24.json             # Base24 alphabet mapping and conversion tests
│   └── recovery.json           # Shamir's Secret Sharing split & recovery vectors
├── docs/                       # Specifications and limitation guidelines
│   ├── specification.md        # Cryptographic protocol specification
│   └── known-limitations.md    # Security limits and environmental guidelines
├── RELEASE.json                # Structured metadata detailing the latest stable release
├── RELEASE_HASHES.sha256       # Cryptographic hashes of all key repository files
└── omdp39-release-signing.pub  # Public Minisign key used to verify signatures
```

---

## 🛡️ Security Vulnerability Reporting

If you detect a vulnerability, please do not open a public issue. File a private report via the email specified in **[SECURITY.md](SECURITY.md)**.
