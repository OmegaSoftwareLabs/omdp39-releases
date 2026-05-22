# Cryptographic Verification Guide

This guide provides step-by-step instructions to verify the integrity and authenticity of the **OMDP39 Standalone Offline Tool** (`omdp39-tool-vX.Y.Z-offline.html`). 

By performing these steps, you can guarantee that the file has not been altered, corrupted, or tampered with, and that it was officially signed by **OmegaSoftwareLabs**.

---

## 🔑 Public Keys & Verification Artifacts

All verification assets are available in this repository:
- **Public Signing Key**: [omdp39-release-signing.pub](omdp39-release-signing.pub)
- **Signature File**: `downloads/omdp39-tool-vX.Y.Z-offline.html.minisig`
- **Hash Manifest**: `downloads/omdp39-tool-vX.Y.Z-offline.sha256.txt`

---

## 🛠️ Step 1: SHA-256 Checksum Verification

SHA-256 verification confirms that your download is complete and has not been corrupted.

### macOS & Linux
1. Open your terminal.
2. Navigate to the directory containing the downloaded HTML tool and the `.sha256.txt` file.
3. Run the following command:
   ```bash
   shasum -a 256 -c omdp39-tool-v1.0.17-offline.sha256.txt
   ```
4. **Expected Output**:
   ```
   omdp39-tool-v1.0.17-offline.html: OK
   ```

### Windows (PowerShell)
1. Open PowerShell.
2. Navigate to the directory with your files.
3. Compute the hash of the downloaded HTML:
   ```powershell
   Get-FileHash .\omdp39-tool-v1.0.17-offline.html -Algorithm SHA256
   ```
4. Read the contents of the hash file to compare:
   ```powershell
   Get-Content .\omdp39-tool-v1.0.17-offline.sha256.txt
   ```
5. Ensure the computed hash matches the hash inside the `.sha256.txt` file exactly.

---

## 🔏 Step 2: Minisign Cryptographic Verification

Minisign verification guarantees the authenticity of the release by verifying the signature against our public key.

### 1. Install Minisign
- **macOS (via Homebrew)**:
  ```bash
  brew install minisign
  ```
- **Windows (via Scoop / Winget)**:
  ```powershell
  scoop install minisign
  # OR
  winget install jedisct1.minisign
  ```
- **Linux (Debian/Ubuntu)**:
  ```bash
  sudo apt-get install minisign
  ```
- **Direct Download**: Obtain pre-compiled binaries from the official [Minisign Releases](https://github.com/jedisct1/minisign/releases).

### 2. Verify the Signature
Run the following command in the directory containing the HTML file, the signature file, and the public key `omdp39-release-signing.pub`:

```bash
minisign -V -p omdp39-release-signing.pub -m omdp39-tool-v1.0.17-offline.html
```

*Note: If the signature file is in the same directory, minisign automatically searches for it. If you need to specify it manually, use the `-x` flag:*
```bash
minisign -V -p omdp39-release-signing.pub -m omdp39-tool-v1.0.17-offline.html -x omdp39-tool-v1.0.17-offline.html.minisig
```

### 3. Expected Successful Output
```
Signature and comment signature verified
Trusted comment: timestamp: [...]	file: omdp39-tool-v1.0.17-offline.html
```

> [!CAUTION]
> **Warning on Verification Failure**
> If you receive an error message such as `Invalid signature` or `Signature verification failed`, do not open or use the offline HTML tool under any circumstances. Immediately report the issue via the contacts listed in [SECURITY.md](SECURITY.md).
