# Extensive Benchmarking of community detection algorithms

[![Paper](https://img.shields.io/badge/bioRxiv-10.1101%2F2025.05.07.652778-2ea44f)](https://doi.org/10.1101/2025.05.07.652778) [![Project page](https://img.shields.io/badge/Project_page-ramanlab.github.io-ee2128)](https://ramanlab.github.io/software/benchmcommdetection/) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Description
This project contains analysis and results from artificial and social benchmark analysis.

## Benchmark Workflow
![Benchmark Workflow](Figures/Fig4.png)

## Folder Structure
- `Figures/`: Contains the figures used in the project.
- `LFR_Results/`: Contains results from artificial benchmark analysis.
- `Social_benchmark_results/`: Contains results from social benchmark analysis.
- `Social_networks/`: Contains datasets used for benchmarking.
- `LFR_networks/`: Folders containing LFR networks used for benchmarking.
- `ppi_data/`:Directory containing the data and results from gene enrichment analysis
- `community_detection/`: Contains the Python module developed for implementing community detection algorithms. This directory also includes a README file with detailed information about the package.

## Usage
To reobtain the figures, run the following Jupyter notebooks:
- `LFR_Results.ipynb`
- `Social_Results.ipynb`
- `Estimating_mu.ipynb`
- `Gene_enrichment.ipynb`


## Installation
To install the Python module for community detection, navigate to the `community_detection` directory and run:

```bash
pip install .
```

## Citation

If you use BenchmCommDetection in your work, please cite:

> R Sapna, Harikeshav Karthik, Karthik Raman (2025). Extensive Benchmarking of Community Detection Algorithms. *bioRxiv*. [doi:10.1101/2025.05.07.652778](https://doi.org/10.1101/2025.05.07.652778)

```bibtex
@article{Sapna2025Extensive,
  author  = {R Sapna and Harikeshav Karthik and Karthik Raman},
  title   = {Extensive Benchmarking of Community Detection Algorithms},
  journal = {bioRxiv},
  year    = {2025},
  doi     = {10.1101/2025.05.07.652778}
}
```

## Learn more

- **Project page:** [ramanlab.github.io/software/benchmcommdetection](https://ramanlab.github.io/software/benchmcommdetection/): an overview, how others have used it, and related publications
- **Lab:** [Computational Systems Biology Lab, IIT Madras](https://ramanlab.github.io/)

## License

The lab's code is released under the [MIT License](LICENSE). Bundled third-party algorithm implementations keep their own licences (see the licence files in their folders).
