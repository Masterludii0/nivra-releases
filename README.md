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
The workflow uses only the public key from the `NIVRA_UPDATE_PUBLIC_KEY`
repository variable; the private key never leaves the maintainer's MacBook.
