# OMDP39 Release Process

## Version separation

Each release must document:

- `webUiVersion`
- `offlineArtifactVersion`
- `cryptoCoreVersion`
- `protocolVersion`
- `shareFormatVersion`
- `base24Version`

## Required public files

- `RELEASE.json`
- `RELEASE_HASHES.sha256`
- `downloads/omdp39-tool-vX.Y.Z-offline.html`
- `downloads/omdp39-tool-vX.Y.Z-offline.sha256.txt`
- `downloads/omdp39-tool-vX.Y.Z-offline.html.minisig`
- `downloads/omdp39-release-signing.pub`
- `VERIFY.md`
- `BUILD.md`
- `changelog.html`

## Public release metadata scope

This website package does not integrate external release metadata. Until a public external release is fully synchronized with the website artifact, the website must use `omdp39.io` as the authoritative release source and must not claim public source reproducibility.
