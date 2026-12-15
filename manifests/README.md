# Manifests

One JSON manifest per published dependency set, named after the set, for
example `windows-x64-cpython3.12.10-2026.12.15.json`.

Each manifest records, for every file in the set:

- `name`: file name as downloaded.
- `version`: exact upstream version.
- `size`: size in bytes.
- `sha256`: SHA-256 of the file, lowercase hex.
- `url`: download URL in this repository (Release asset or raw file).
- `source`: upstream project and original distribution source.
- `license`: path to the license file under `licenses/`.

Manifests are immutable once published. A corrected set gets a new manifest
name; the old manifest stays so older installers keep working.

See `manifest.schema.json` for the exact shape.
