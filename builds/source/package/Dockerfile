# moe-muse-seed-oracle checker image (GitHub Packages / GHCR)
FROM python:3.12-slim
WORKDIR /oracle
COPY harness/harness.py harness/constraints.json ./
COPY README.md CATALOGUE.md ./
# Default: show checker help; scans are run explicitly by the operator.
CMD ["python3","harness.py","--help"]
