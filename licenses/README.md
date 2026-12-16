# Licenses

License texts and notices for everything redistributed in this repository.

- `PSF-LICENSE.txt` — Python Software Foundation License Version 2, covering
  CPython. Redistribution is permitted provided the PSF license agreement
  and copyright notice are retained; they are included here and must travel
  with every copy.
- `CPython-3.12.10-LICENSE.txt` — the full `LICENSE.txt` from the official
  CPython 3.12.10 embeddable distribution, including the licenses of the
  components bundled with it. It also travels inside the payload as
  `python\LICENSE.txt` and `licenses\PSF-LICENSE.txt`.
- `yt-dlp-UNLICENSE.txt` — the Unlicense, covering the yt-dlp PyPI wheel.

Per-library license files for the `python-runtime-3.12.10-1` set, copied
verbatim from each wheel's `dist-info`:

| File | Library | License |
| --- | --- | --- |
| `yt-dlp-2026.12.12-LICENSE.txt` | yt-dlp 2026.12.12 | Unlicense |
| `ytmusicapi-1.11.5-LICENSE.txt` | ytmusicapi 1.11.5 | MIT |
| `pykakasi-2.3.0-COPYING.txt` | pykakasi 2.3.0 | GPL-3.0-or-later |
| `pypinyin-0.55.0-LICENSE.txt` | pypinyin 0.55.0 | MIT |
| `hangul-romanize-0.1.0-LICENSE.txt` | hangul-romanize 0.1.0 | BSD-3-Clause |
| `jaconv-0.5.0-LICENSE.txt` | jaconv 0.5.0 | MIT |
| `Unidecode-1.4.0-LICENSE.txt` | Unidecode 1.4.0 | GPL-2.0-or-later |
| `Deprecated-1.3.1-LICENSE.rst` | Deprecated 1.3.1 | MIT |
| `wrapt-2.5.2-LICENSE.txt` | wrapt 2.5.2 | BSD-2-Clause |
| `requests-2.34.2-LICENSE.txt` (+ `requests-2.34.2-NOTICE.txt`) | requests 2.34.2 | Apache-2.0 |
| `urllib3-2.8.1-LICENSE.txt` | urllib3 2.8.1 | MIT |
| `certifi-2026.11.20-LICENSE.txt` | certifi 2026.11.20 | MPL-2.0 |
| `charset-normalizer-3.5.3-LICENSE.txt` | charset-normalizer 3.5.3 | MIT |
| `idna-3.22-LICENSE.md` | idna 3.22 | BSD-3-Clause |

Each additional Python library published here must add its license file to
this folder, and the dependency manifest must reference it.
