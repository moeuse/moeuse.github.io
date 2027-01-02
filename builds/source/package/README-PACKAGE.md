# GitHub Packages — honest option
Recommended: GHCR container `ghcr.io/moeuse/moe-muse-seed-oracle` (checker image).
Why not npm/PyPI-style: codebase is C scanners + Python harness, no JS library;
an npm package would be fake packaging. GHCR needs only Dockerfile + Actions
workflow (staged here), published on release. Image contains checker + dataset
only; corpora/checkpoints/hit files never included.
