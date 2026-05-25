# OMDP39 Release Verification

This document explains how to verify the signed OMDP39 offline release artifact.

## Current signed offline artifact

- File: `downloads/omdp39-tool-v1.0.25-offline.html`
- SHA-256: `17f185105e89321efedb9870a20600ede891e4661c5f781ca575e4d83a66791c`
- Signature: `downloads/omdp39-tool-v1.0.25-offline.html.minisig`
- Public key: `downloads/omdp39-release-signing.pub`

## Verify SHA-256

```bash
shasum -a 256 -c omdp39-tool-v1.0.25-offline.sha256.txt
```

Expected result:

```text
omdp39-tool-v1.0.25-offline.html: OK
```

## Verify minisign signature

```bash
minisign -Vm omdp39-tool-v1.0.25-offline.html \
  -p omdp39-release-signing.pub
```

## Release metadata scope

This website release intentionally does not integrate external release metadata. Verify the signed offline artifact using the SHA-256 checksum, minisign signature, and public signing key published on `omdp39.io`.
