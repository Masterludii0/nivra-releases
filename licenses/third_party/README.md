# Third-party license notices

Each vendored component has a notice here. The summary for users and
distributors is in [`THIRD_PARTY_NOTICES.md`](../../THIRD_PARTY_NOTICES.md).

| File | Component | License |
|---|---|---|
| `Chromium-BSD-3-Clause.txt` | Chromium 160.0.8195.19 | BSD-3-Clause |
| `adblock-rust-MPL-2.0.txt` | adblock-rust 0.13.6 and Brave adblock components | MPL-2.0 |
| `filter-lists.txt` | EasyList/EasyPrivacy and other filter lists (fetched at runtime) | GPL-3.0+ / CC-BY-SA-3.0+ or publisher license |

Chromium's complete third-party credits are in `chrome://credits` and in
`LICENSES.chromium.html` in the Chromium source tree. The MPL-2.0 text is the
repository [`LICENSE`](../../LICENSE). The source for MPL-covered files is the
upstream project plus this repository; the release source archive contains the
exact snapshot.

The filter-list catalogue with URLs, licenses and attribution is
[`filters/catalog.json`](../../filters/catalog.json); the bundled notice is
[`filters/NOTICE.txt`](../../filters/NOTICE.txt).

Before a release, check that every vendored component has a notice and that no
GPL-licensed browser code was added to the binary. This directory is not legal
advice; see [`docs/legal/LICENSES.md`](../../docs/legal/LICENSES.md).
