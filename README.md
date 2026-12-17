# Widget Vault Localization
Community localization patches for the Widget Vault Android app.
Original widgets and artwork are downloaded from Xiaomi, never stored here.
The independent app/research repository remains private.

index.json lists physically validated translations keyed by productId,
MAML version, size and locale, with revision, original URL/SHA-256 and patch
path/SHA-256. Each patch contains byte-range UTF-8 edits to specific XML
entries; original and modified entry hashes are required. No arbitrary code,
ZIP assets or Xiaomi application binaries are published. Only validated,
explicitly free original variants are eligible.

Clients must verify the original archive, exact catalog identity and patch
hash before applying edits, and validate the resulting archive. If no matching
translation is available, use the official original. A changed original hash
requires a new reviewed patch. Revisions are immutable; the index selects
the current approved revision. Do not replace old revision files.
