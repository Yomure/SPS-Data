# Ultra-Precise Quantum Projective Designs from Commuting Interactions

Data for [arXiv:2609.03925](https://arxiv.org/abs/2609.03925).

From this directory, open [plot.ipynb](plot.ipynb) in a Python 3 Jupyter environment with NumPy, pandas, and Matplotlib. The notebook reads [results/](results/) and saves figures and tables in `figures/`.

| Data | Experiment |
| --- | --- |
| `sparse_summary.csv`, `shh_summary.csv` | GHZ fidelity and gate counts at 48, 72 and 96 qubits, with 10,000 bases per setting |
| `sparse_costs.csv` | Additional gate counts from 10,000 circuits per setting |
| `per_state_600q_5k.csv`, `summary_600q_5k.csv` | Fidelity variance for 50 stabilizer states sharing 5,000 bases per setting at 600 qubits |

The [raw data](raw/) are optional for plotting. Direct and compiled readouts share the same logical measurement bases. The notebook also reports the theoretical bias bounds and gate counts interpolated at a GHZ deviation of 0.15.
