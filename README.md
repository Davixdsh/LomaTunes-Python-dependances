# LomaTunes Python dependances

Public, versioned storage for the Python runtime dependencies used by
LomaTunes for Windows.

## Purpose

The LomaTunes Windows installer is large mainly because it embeds CPython
and its Python libraries. This repository holds fixed, versioned copies
of those Python dependencies so a smaller online installer can
download exactly the versions it was built for, verify their SHA-256 hashes,
and install them locally.

Old versions are **kept**. They are not deleted when a newer version is
added, so an older installer that points at an older dependency version does
not break.

## Scope

Included here:

- CPython embeddable runtime for Windows x64 (currently 3.12.10 in
  LomaTunes Windows).
- Python libraries used by the embedded runtime, such as yt-dlp and
  ytmusicapi, at fixed versions.
- A manifest for each published dependency set, with file names, versions,
  sizes, SHA-256 hashes, upstream sources, and license references.

Not included here:

- Microsoft prerequisites such as the Windows App SDK Runtime and the
  Visual C++ Redistributable. Those are distributed with the LomaTunes
  installer itself or downloaded from Microsoft's official links, because
  Microsoft permits distributing them with an application, not as a
  stand-alone offering.
- LomaTunes application code. That lives in the LomaTunes app repository.
- Secrets, tokens, cookies, or credentials of any kind.

## Published sets

| Set | Payload | Size | SHA-256 |
| --- | --- | --- | --- |
| `python-runtime-3.12.10-1` | [lomatunes-python-runtime-3.12.10-1-windows-x64.zip](https://github.com/Davixdsh/LomaTunes-Python-dependances/releases/download/python-runtime-3.12.10-1/lomatunes-python-runtime-3.12.10-1-windows-x64.zip) | 21,337,216 bytes | `38ce843861fd9041708675ea0237ef49157be854cae3ed8525525cda06217871` |

Each set is published as a GitHub Release with an immutable tag, a manifest
under `manifests/`, and a folder under `versions/` describing its contents
and extraction layout. Extract the payload zip root beside `LomaTunes.exe`:
it provides `python\` (embedded CPython with `Lib\site-packages`),
`python312.dll`, `vcruntime140.dll`, and `vcruntime140_1.dll` beside the
executable, plus `licenses\`. `python-app\` (LomaTunes' own Python code)
ships with the installer itself, not here.

## Layout

```text
manifests/   Machine-readable dependency manifests (JSON), one per set.
versions/    Versioned dependency payloads. One folder per dependency set.
licenses/    License texts and notices for everything redistributed here.
```

Dependency payloads are published as GitHub Release assets or versioned
folders, never overwritten in place. A published version is immutable: if a
file must change, it is published under a new version name with a new hash.

## Integrity

Every manifest entry carries the SHA-256 of the file it describes. The
installer must verify the hash after download and refuse to use a file whose
hash does not match.

## Licenses

- CPython is redistributed under the Python Software Foundation License
  Version 2; see `licenses/PSF-LICENSE.txt` and the full license text from
  the embeddable distribution in `licenses/CPython-3.12.10-LICENSE.txt`. The
  PSF license agreement and copyright notice travel with every copy.
- yt-dlp (PyPI wheel) is under the Unlicense; see
  `licenses/yt-dlp-UNLICENSE.txt`.
- Each additional Python library keeps its own license; the manifest for a
  dependency set references the license file for every component in it, and
  `licenses/README.md` lists them all.

## Status

First payload published: `python-runtime-3.12.10-1`, the exact dependency
set of the current offline installer, ready for the online installer to
download and verify.
