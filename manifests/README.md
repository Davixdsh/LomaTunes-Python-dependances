# Manifests

One JSON manifest per published dependency set, named after the set, for
example `python-runtime-3.12.10-1.json`.

The first `files` entry is the ready-to-extract payload zip published as a
GitHub Release asset of this repository. The remaining entries are the
upstream components inside that payload (the CPython embeddable zip and each
PyPI wheel), recorded so their origin, exact version, and hash can be
audited.

Each manifest records, for every file in the set:

- `name`: file name as downloaded.
- `version`: exact upstream version.
- `size`: size in bytes.
- `sha256`: SHA-256 of the file, lowercase hex.
- `url`: download URL — in this repository (Release asset) for the payload,
  the upstream URL (python.org / PyPI) for components inside it.
- `source`: upstream project and original distribution source.
- `license`: path to the license file under `licenses/`.

Manifests are immutable once published. A corrected set gets a new manifest
name; the old manifest stays so older installers keep working.

See `manifest.schema.json` for the exact shape.
