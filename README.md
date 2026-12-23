# Constant-depth global shadow estimation

This repository contains the results and plotting notebook for [*Constant-depth global shadow estimation*](https://arxiv.org/abs/2609.10408).

## Data

| Directory | Contents |
| --- | --- |
| [`results/bias_vs_gamma/`](results/bias_vs_gamma/) | Estimates and variances as the sampling parameter `gamma` varies. |
| [`results/bias_vs_n/`](results/bias_vs_n/) | Trial-level estimates, reference values, and bias as the number of qubits varies. |
| [`results/compare_exp/`](results/compare_exp/) | Benchmarks for IQP, local random Clifford circuits, and the shallow-shadow protocol. File names identify the protocol, state, observable, and run parameters. |
| [`results/hadamard_trick/`](results/hadamard_trick/) | Estimates and variances for the Hadamard-trick experiments. |
| [`results/time_vs_n/`](results/time_vs_n/) | Average classical postprocessing time per shot by qubit count. Timing columns are in seconds; multiply by 1,000 to plot in milliseconds. |

## Plotting

Open [`plot.ipynb`](plot.ipynb) in a Python 3 Jupyter environment with NumPy, pandas, and Matplotlib. Run it from the repository root so its relative paths resolve to the included CSVs. For the postprocessing-time plot, use the CSV values converted directly to milliseconds.

## License

The code and datasets in this repository are available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
