# Known Limitations

## Public checksum is not authentication

The current 22-bit checksum helps detect accidental transcription, engraving, or reading errors. It is not a cryptographic authentication mechanism against malicious manipulation because the checksum domain key is public.

## Browser execution

The web tool runs in the browser. For real seed material, prefer the verified offline HTML file on a trusted, disconnected device.

## JavaScript memory

JavaScript cannot reliably zeroize strings or memory in the same way as low-level native code.

## Clipboard risk

Clipboard use may expose sensitive material to local apps, browser extensions, or clipboard managers.

## Public Release auf omdp39.io

An external public release repository is not integrated in this website release until its artifacts, signatures and hashes are fully synchronized.
