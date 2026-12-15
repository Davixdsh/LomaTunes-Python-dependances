# LomaTunes Python dependances

Public, versioned storage for the Python runtime dependencies used by
LomaTunes for Windows.

## Purpose

The LomaTunes Windows installer is large mainly because it embeds CPython
and its Python libraries. This repository will hold fixed, versioned copies
of those Python dependencies so a future smaller online installer can
download exactly the versions it was built for, verify their SHA-256 hashes,
and install them locally.

Old versions are **kept**. They are not deleted when a newer version is
added, so an older installer that points at an older dependency version does
not break.

## Scope

Included here, when published:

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
  Version 2; see `licenses/PSF-LICENSE.txt`. The PSF license agreement and
  copyright notice travel with every copy.
- yt-dlp (PyPI wheel) is under the Unlicense; see
  `licenses/yt-dlp-UNLICENSE.txt`.
- Each additional Python library keeps its own license; the manifest for a
  dependency set references the license file for every component in it.

## Status

Initial structure only. No dependency payload has been published yet, and the
LomaTunes Windows installer does not download from this repository yet. The
current installer remains fully offline.
