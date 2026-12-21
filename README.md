# SPS datasets

This repository provides data and plotting notebooks for two quantum-measurement studies:

| Study | Data | Notebook |
| --- | --- | --- |
| [Constant-depth global shadow estimation](https://arxiv.org/abs/2609.10408) | [CSV results](results/) | [plot.ipynb](plot.ipynb) |
| [Ultra-Precise Quantum Projective Designs from Commuting Interactions](https://arxiv.org/abs/2609.03925) | [SparseIQP tables and sample records](datasets/sparse-iqp/) | [SparseIQP plot.ipynb](datasets/sparse-iqp/plot.ipynb) |

The two datasets have independent notebooks and working directories.

## Constant-depth global shadow estimation

| Directory | Contents |
| --- | --- |
| [`results/bias_vs_gamma/`](results/bias_vs_gamma/) | Estimates and variances as the sampling parameter `gamma` varies. |
| [`results/bias_vs_n/`](results/bias_vs_n/) | Trial-level estimates, reference values, and bias as the number of qubits varies. |
| [`results/compare_exp/`](results/compare_exp/) | Benchmarks for IQP, local random Clifford circuits, and the shallow-shadow protocol. File names identify the protocol, state, observable, and run parameters. |
| [`results/hadamard_trick/`](results/hadamard_trick/) | Estimates and variances for the Hadamard-trick experiments. |
| [`results/time_vs_n/`](results/time_vs_n/) | Average classical postprocessing time per shot by qubit count. Timing columns are in seconds; multiply by 1,000 to plot in milliseconds. |

### Plotting

Open [`plot.ipynb`](plot.ipynb) in a Python 3 Jupyter environment with NumPy, pandas, and Matplotlib. Run it from the repository root so its relative paths resolve to the included CSVs. For the postprocessing-time plot, use the CSV values converted directly to milliseconds.

## SparseIQP

Use [the SparseIQP dataset guide](datasets/sparse-iqp/README.md) for the result tables, notebook, and optional raw NPZ records. Run the SparseIQP notebook from its own directory.
