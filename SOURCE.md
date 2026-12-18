# Source

Each release carries the complete corresponding source for the parts written
for this project, at the exact commits that were built:

- `src-norns-panicos-<rev>.tar.gz`: the host app, Studio, views, norns patch
  set, rootfs Dockerfile, build and test scripts
- `src-ingenue-<rev>.tar.gz`, `src-warp_pipe-<rev>.tar.gz`,
  `src-sc-plugins-arm64-<rev>.tar.gz`

To rebuild, follow `platforms/nextui/scripts/build-nextui.sh` in the
norns-panicos bundle, with the other bundles unpacked next to it.

Upstream components are fetched at the pinned versions listed in
THIRD-PARTY.md. The Debian packages, with exact versions, are listed in
`debian-packages.txt`; their source is at https://snapshot.debian.org.
To request the corresponding source of any GPL component included in a
release, open an issue on this repository (available for three years after that release).
