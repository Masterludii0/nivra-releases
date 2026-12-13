# Third-party notices

Nivra includes or depends on the components below. This file is a summary;
the license texts and source references are in
[`third_party/licenses/`](third_party/licenses/) and in the source archive for
each release.

## Chromium

- Component: Chromium `160.0.8195.19` (browser engine, Blink, V8, network
  stack, sandbox, UI toolkit).
- Copyright: The Chromium Authors and contributors.
- License: BSD 3-Clause.
- Source: <https://chromium.googlesource.com/chromium/src/> at the pinned tag.
- Full license: [`third_party/licenses/Chromium-BSD-3-Clause.txt`](third_party/licenses/Chromium-BSD-3-Clause.txt).
- The complete third-party credits are available in the browser at
  `chrome://credits` and in Chromium's `LICENSES.chromium.html` in the source
  tree.

Nivra's changes to Chromium are in `patches/0001-nivra-tree.patch` and are
released under BSD 3-Clause, like Chromium.

## adblock-rust

- Component: `adblock-rust` 0.13.6 (commit `1108c61472dd5a29ae56388ee936048c4fe5a69f`).
- Copyright: Brave Software, Inc. and contributors.
- License: Mozilla Public License 2.0 (MPL-2.0).
- Source: <https://github.com/brave/adblock-rust>.
- Notice: [`third_party/licenses/adblock-rust-MPL-2.0.txt`](third_party/licenses/adblock-rust-MPL-2.0.txt).
- The MPL-2.0 text is in the repository [`LICENSE`](LICENSE). The source for
  the MPL-covered files is this repository and the upstream project; the
  release source archive contains the exact snapshot.

## Brave adblock components

- Components: `adblock-cxx` and the `AdBlockEngine`/cosmetic wrapper derived
  from Brave Core (commit `9407a970`, as recorded in
  `third_party/README.md`).
- Copyright: Brave Software, Inc. and contributors.
- License: MPL-2.0.
- Source: the Brave Core repository at the recorded commit, plus this
  repository for Nivra's modifications.
- Notice: [`third_party/licenses/adblock-rust-MPL-2.0.txt`](third_party/licenses/adblock-rust-MPL-2.0.txt)
  (same MPL-2.0 terms; component-specific source paths are listed in
  `third_party/README.md`).

## cxx

- Component: `cxx` 1.0.206, used through Chromium's third-party tree.
- License: MIT OR Apache-2.0.
- Source and license text: Chromium's `third_party/rust/cxx` and its
  `LICENSE` files in the pinned source tree.

## Filter lists

The full EasyList, EasyPrivacy, Liste FR, AdGuard and uBlock lists are **not
embedded** in the Nivra installer. They are fetched at runtime from their
publishers, cached locally and used under their own licenses:

- EasyList / EasyPrivacy: GPL-3.0-or-later OR CC-BY-SA-3.0-or-later;
- Liste FR, AdGuard lists, uBlock filters: GPL-3.0 (or the license stated by
  the publisher);
- the list metadata and license URLs are in `filters/catalog.json`.

See [`filters/NOTICE.txt`](filters/NOTICE.txt) and
[`third_party/licenses/filter-lists.txt`](third_party/licenses/filter-lists.txt).
A small fallback list maintained by the Nivra project is bundled so that basic
blocking works offline; it is not a copy of the EasyList files.

## Rust and other dependencies

The ad-blocking crate and its transitive Rust dependencies are pinned in
`src/adblock/Cargo.lock`. Their license texts are available from the crate
sources and are included in the release source archive / SBOM. Chromium's
third-party dependencies are covered by Chromium's `LICENSES.chromium.html`.

## Source availability

Nivra's original code is MPL-2.0; the Chromium patches are BSD-3-Clause. The
source for each published binary is the corresponding tag in this repository
plus the pinned Chromium source. MPL-covered files are available under
MPL-2.0; see [`docs/legal/LICENSES.md`](docs/legal/LICENSES.md).

This summary is not legal advice. See `docs/legal/LICENSES.md` for the
obligations and the points that require legal review.
