# Versions

Versioned dependency payloads live here or as GitHub Release assets of this
repository, one immutable set per folder/tag, for example:

```text
versions/windows-x64-cpython3.12.10-2026.12.15/
```

Published sets:

- `python-runtime-3.12.10-1/` — CPython 3.12.10 embeddable x64 plus the
  pinned Python libraries of the current LomaTunes Windows installer,
  published as the GitHub Release
  [python-runtime-3.12.10-1](https://github.com/Davixdsh/LomaTunes-Python-dependances/releases/tag/python-runtime-3.12.10-1).
  See the folder's README for the payload URL, size, SHA-256, and extraction
  layout.

Rules:

- Never overwrite or delete a published version. Older LomaTunes installers
  may still point at it.
- Every payload file must be listed in the matching manifest under
  `manifests/` with its SHA-256.
- Every component must have its license under `licenses/`.
- No Microsoft prerequisites (Windows App SDK Runtime, Visual C++
  Redistributable) are stored here; those ship with the installer or come
  from Microsoft's official links.
- No secrets, tokens, cookies, or credentials.
