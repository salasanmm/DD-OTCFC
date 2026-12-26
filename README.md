# DD-OTCFC

Code and data for the paper “Dual-stream multi-energy load forecasting via orthogonal transformation and continuous-time modeling.” The repository contains the DD-OTCFC implementation, supporting model layers, configuration, and input datasets included with the project archive.

## Contents

- `main.py`: training and evaluation entry point
- `test_model/DDOTCFC.py`: DD-OTCFC model
- `layers/`: model components and forecasting baselines
- `data/`: CSV inputs and orthogonal basis matrices
- `get_config.py`, `trainer.py`, `metrics.py`, `util.py`: configuration and training utilities

## Run

Install the Python packages used by the project (`torch`, `numpy`, `pandas`, `matplotlib`, and `ptflops`), then run:

```bash
python main.py
```

The default configuration is defined in `get_config.py`. The default CSV input is `data/dataset_input_jiuzheng.csv`; options for sequence length, prediction horizon, training, and device are defined in `main.py`.

## Data and reproducibility

The data files are the versions supplied with this project. Please check dataset permissions and describe the exact preprocessing and train/validation/test split used for any reported results. Model checkpoints and generated outputs are not included.
