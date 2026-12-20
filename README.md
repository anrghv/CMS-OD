# CMS-OD

Examples and workflows for working with **CMS Open Data** from the [CERN Open Data Portal](https://opendata.cern.ch/).

> [!NOTE]
> All work in this repository is built exclusively using **public tools** and **publicly available information**. No private, proprietary, or restricted datasets or software are used.

## Overview

This repository collects reproducible examples, analysis scripts, and notes for exploring and analyzing publicly released CMS (Compact Muon Solenoid) collision and simulated datasets.

## Getting Started

The computing infrastructure for this repository is heavily based on the **Google Colab** computing ecosystem, making it easy to run and reproduce examples directly in the browser without local setup.

Depending on the specific example, you will typically use standard open-source particle physics and data-science tools:

- **Python** (e.g., `uproot`, `awkward`, `coffea`, `vector`, `matplotlib`)
- **ROOT** / **PyROOT**
- **CMSSW** (via official CMS Open Data Docker/Podman containers)
- **XRootD** (`xrdcp` / `root://eospublic.cern.ch/...`) for streaming or downloading public datasets

Refer to individual example directories for specific environment setup and instructions.

## Resources

- [CERN Open Data Portal](https://opendata.cern.ch/)
- [CMS Open Data Guide](https://cms-opendata-guide.web.cern.ch/)
- [CMS Open Data Workshop Materials](https://cms-opendata-workshop.github.io/)

## Disclaimer & License

- CMS Open Data datasets are released by the CMS Collaboration under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) public domain dedication.
- This repository is an independent collection of educational examples and is not an official CMS Collaboration product.
