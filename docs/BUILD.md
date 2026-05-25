# OMDP39 Build Notes

This document describes the expected local build and validation flow for the static website package.

## Requirements

- Node.js / npm
- Python 3
- minisign only for release-signature verification/signing workflows

## Validate web package

```bash
npm install
npm run vendor:fonts
npm run web:check
npm run web:font-check
npm run web:offline-check
npm run web:test-vectors
```

## Validate JSON test vectors

```bash
find test-vectors -name "*.json" -print0 | xargs -0 -n1 python -m json.tool >/dev/null
```

## Offline artifact

The signed offline artifact currently referenced by this web package is:

```text
downloads/omdp39-tool-v1.0.25-offline.html
```

The website release and the signed artifact version are intentionally documented separately until a synchronized signed offline artifact is released.
