# diting-webplatform-truth

Immutable webplatform measurement truth consumed by Diting generators.

This repository intentionally stores measurement data outside the product source
repository. Files under `fonts/145/` are zstd-compressed Chrome 145 font truth
JSON captures. `manifests/font-145-manifest.json` pins raw and compressed sizes
and SHA-256 hashes. Consumers must verify hashes after decompression; do not edit
these captures in place. New Chrome captures should be added as new immutable
files/manifests rather than replacing existing truth.

Provenance: migrated from `yinnho/diting` commit
`b554a87b433225b2a8b56f9a12c5a405891e3e78` (`tools/webplatform/chrome/`).
The Chrome 145 captures cannot necessarily be recaptured in the original
environment; treat them as irreplaceable data assets.
