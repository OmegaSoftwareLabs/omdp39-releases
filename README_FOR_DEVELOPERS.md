# OMDP39 v1.0.25 — GitHub Release Handoff

Company: OmegaSoftwareLabs

## Goal

Please update the public GitHub release repository `OmegaSoftwareLabs/omdp39-releases` with the new v1.0.25 release artifacts.

The old v1.0.17 release may remain available for historical purposes, but it must no longer be presented as the current/latest recommended offline release.

## Current release scope

- Current website release: `v1.0.25`
- Current signed offline artifact: `v1.0.25`
- Supported public seed lengths in this release: `12-word` and `24-word` BIP39 seeds
- Signature format: `minisign`
- Public release repository: `OmegaSoftwareLabs/omdp39-releases`

## Files to publish

Publish the following files from this package:

```text
downloads/omdp39-tool-v1.0.25-offline.html
downloads/omdp39-tool-v1.0.25-offline.sha256.txt
downloads/omdp39-tool-v1.0.25-offline.html.minisig
downloads/omdp39-release-signing.pub
RELEASE.json
RELEASE_HASHES.sha256
VERSION
VERIFY.md
SECURITY.md
test-vectors/
docs/
```

## Correct SHA-256 for the offline HTML

```text
17f185105e89321efedb9870a20600ede891e4661c5f781ca575e4d83a66791c
```

## Files that must never be published

Do not commit, upload, or attach any private signing material.

Never publish:

```text
*.key
PRIVATE_DO_NOT_UPLOAD/
omdp39-release-signing.key
omdp39-signing-private/
```

Before committing, run:

```bash
find . -name "*.key" -print
find . -name "PRIVATE_DO_NOT_UPLOAD" -print
find . -name "*signing.key" -print
```

All three commands must return no output.

## Verify before publishing

From the folder containing the release files:

```bash
shasum -a 256 downloads/omdp39-tool-v1.0.25-offline.html
cat downloads/omdp39-tool-v1.0.25-offline.sha256.txt
```

The hash must match:

```text
17f185105e89321efedb9870a20600ede891e4661c5f781ca575e4d83a66791c
```

Verify the minisign signature:

```bash
minisign -Vm downloads/omdp39-tool-v1.0.25-offline.html \
  -p downloads/omdp39-release-signing.pub
```

If verification fails, do not publish.

## GitHub release instructions

Create a new GitHub release:

```text
Tag:   v1.0.25
Title: OMDP39 Tool v1.0.25
```

Attach these assets:

```text
omdp39-tool-v1.0.25-offline.html
omdp39-tool-v1.0.25-offline.sha256.txt
omdp39-tool-v1.0.25-offline.html.minisig
omdp39-release-signing.pub
RELEASE.json
RELEASE_HASHES.sha256
```

Mark `v1.0.25` as the latest release.

## Important note about previous key handling

There was a previous packaging mistake involving signing key material. Only the public release files contained in this package should be used for the GitHub release. Private key files must never be committed or uploaded.
