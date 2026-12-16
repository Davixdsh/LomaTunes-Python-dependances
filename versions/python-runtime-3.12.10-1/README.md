# python-runtime-3.12.10-1

First published dependency set: the exact Python runtime shipped in the
LomaTunes Windows offline installer release `windows-setup-5bdde38`
(LomaTunes-app CI run 49699740278), packaged for the online installer.

- Release: https://github.com/Davixdsh/LomaTunes-Python-dependances/releases/tag/python-runtime-3.12.10-1
- Payload: `lomatunes-python-runtime-3.12.10-1-windows-x64.zip`
  - Size: 21,337,216 bytes
  - SHA-256: `38ce843861fd9041708675ea0237ef49157be854cae3ed8525525cda06217871`
  - URL: https://github.com/Davixdsh/LomaTunes-Python-dependances/releases/download/python-runtime-3.12.10-1/lomatunes-python-runtime-3.12.10-1-windows-x64.zip
- Manifest: `manifests/python-runtime-3.12.10-1.json` (also attached to the
  Release as `manifest.json`), with size, SHA-256, upstream URL, source, and
  license reference for the payload and every upstream component inside it.

## Extraction layout

Extract the zip root into the LomaTunes install folder, beside
`LomaTunes.exe`:

```text
LomaTunes.exe
python\                 CPython 3.12.10 embeddable x64 (official python.org
                        zip) with Lib\site-packages filled with the pinned
                        wheels; python312._pth already patched
                        (import site + Lib\site-packages)
python312.dll           beside the exe (process loader requirement)
vcruntime140.dll        beside the exe, copied from the official CPython
vcruntime140_1.dll      embeddable zip, as in the offline distribution
licenses\               PSF license + one license file per library
requirements.lock.txt   exact pinned versions in this payload
PAYLOAD.json            component inventory
README.txt
```

`python-app\` (LomaTunes' own Python code) is not in this payload; it ships
with the installer itself. No Microsoft prerequisites are hosted here.

## Pinned libraries

yt-dlp 2026.12.12, ytmusicapi 1.11.5, pykakasi 2.3.0, pypinyin 0.55.0,
hangul-romanize 0.1.0, jaconv 0.5.0, Unidecode 1.4.0, Deprecated 1.3.1,
wrapt 2.5.2 (cp312 win_amd64), requests 2.34.2, urllib3 2.8.1,
certifi 2026.11.20, charset-normalizer 3.5.3 (cp312 win_amd64), idna 3.22.
Every wheel hash was verified against the PyPI release metadata; the
embeddable zip hash matches the one recorded by the LomaTunes Windows CI
(`4acbed6dd1c744b0376e3b1cf57ce906f9dc9e95e68824584c8099a63025a3c3`).

Console-script launchers and yt-dlp shell-completion/man data files are not
included: LomaTunes imports these libraries in-process.

This version is immutable. Corrections get a new version name and a new
hash, never an overwrite.
