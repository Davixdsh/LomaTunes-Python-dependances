# Versions

Versioned dependency payloads live here or as GitHub Release assets of this
repository, one immutable set per folder/tag, for example:

```text
versions/windows-x64-cpython3.12.10-2026.12.15/
```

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
