# Widget Vault Localization
Brazilian Portuguese translations of widgets for Widget Vault.
The independent application/research repository remains private.

## Distribution
index.json (schema 2) lists translations and review candidates by product ID, original
MAML version, dimensions, locale and translation revision.

widgets/pt-BR/<productId>/<version>/<size>/r<revision>.zip contains the
complete localized MTZ-compatible ZIP, including the original artwork.
patches/ contains optional text-only reproducibility patches.

Clients match the exact official catalog ID, size, version and download URL,
require explicit free-price metadata, download the listed ZIP, verify its
byte count and SHA-256, and validate the archive before importing it.
When a compatible translation is unavailable, use the official original.
Revisions are immutable. Only entries with status validated are selected automatically. Review entries are manual-test candidates, not runtime-validated.

The widgets and artwork remain the property of their respective authors.
This is an independent localization project, not affiliated with Xiaomi.
Free availability in the Xiaomi catalog does not establish redistribution
rights. Third-party licenses must be reviewed before wider distribution.

## PT-BR preview release (2026-12-18)

The ptbr-preview-v1 GitHub Release contains 556 automatically translated
MAML packages. Every package was checked for ZIP integrity/CRC, expected
MAML version and manifest structure, and its published SHA-256/size is
recorded in index.json. These are preview translations, not human-reviewed
translations. The catalog is limited to variants explicitly marked free and
packages within Widget Vault's 32 MiB import limit. Please inspect the
translated preview before installing.
