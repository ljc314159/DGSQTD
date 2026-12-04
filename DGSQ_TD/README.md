# DGSQ-TD

Source code for the DGSQ-TD numerical experiments.

## Requirements

- Python 3.10+

```bash
python -m pip install -r requirements.txt
```

## Datasets

- **Intel Berkeley Research Lab Sensor Data:** [Kaggle dataset](https://www.kaggle.com/datasets/divyansh22/intel-berkeley-research-lab-sensor-data).
- **Metro Interstate Traffic Volume:** [Kaggle notebook and data source](https://www.kaggle.com/code/ramyahr/metro-interstate-traffic-volume).

The processed reference datasets (`data/processed/IntelLab.csv` and `data/processed/Metro.csv`) are included for reproducing the experiments.

## Execution

Run the following commands from the project root. Check the settings in `configs/default.json` and the corresponding scripts before running.

1. **Data preparation.** The raw input files are included in `data/raw/`. `IntelLab.csv` retains only the original temperature column, with all 2,313,682 data rows in their original order and original temperature precision; the other seven columns are omitted. `Metro_Interstate_Traffic_Volume.csv` retains only the original `traffic_volume` column, with all 48,204 data rows in their original order and original values; the other eight columns are omitted. The full original datasets can be obtained from the links in the Datasets section above. Retain only temperature and traffic volume, respectively, remove extreme outliers, and randomly select 10,000 values from each dataset. The reference data are provided in `data/processed/` and split into training (7,200), validation (1,800), and GSQ (1,000) values.

2. **Data generation.** Generate ordinary and GSQ sensing reports by adding user-specific biases and scale-dependent Gaussian noise to the reference values:

   ```bash
   python -m Code.CreateData.generate --dataset intel --tasks 500 --users 100 --rho 0.2 --seed 17 --output generated/IntelLab.npz
   python -m Code.CreateData.generate --dataset metro --tasks 500 --users 100 --rho 0.2 --seed 17 --output generated/Metro.npz
   ```

   The generated data are saved in `generated/`. Use `--collusion` to simulate collusion.

3. **Run the method.** The proposed method and baselines are in `Code/Method/`. Run the recruitment comparison:

   ```bash
   python -m Code.Experiment.run_recruitment_control --dataset intel --out results/recruitment_intel.csv --save-logs
   ```

   For Metro, replace `intel` with `metro` and change the output filename. Results are saved in `results/`. Other experiment scripts are in `Code/Experiment/`.
