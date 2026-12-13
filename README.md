# nivra-releases

Official Nivra Browser releases and signed update manifests.

The source code lives in the private repository
[`Masterludii0/nivra-browser`](https://github.com/Masterludii0/nivra-browser).
This repository contains only distribution artifacts: versioned installers,
signed manifests, signatures, checksums and release notes.

## Stable manifest URLs

- Beta: <https://masterludii0.github.io/nivra-releases/win-x64/beta/manifest.json>
- Stable: <https://masterludii0.github.io/nivra-releases/win-x64/stable/manifest.json>
- Health: <https://masterludii0.github.io/nivra-releases/health.json>

No installer or manifest is published yet. The first release will be created
only after the maintainer provisions the production Ed25519 public key and
builds the channel-specific installer.

The `gh-pages` branch contains the static site served by GitHub Pages. The
`main` branch contains this README and the signature-verification workflow.
The workflow reads `key_id` from the manifest and selects the matching public
key from `NIVRA_UPDATE_PUBLIC_KEY_PROD1` or `NIVRA_UPDATE_PUBLIC_KEY_PROD2`.
The private keys never leave the maintainer's MacBook.
