# FH-StackNet: Wheat Yield Estimation in Faisalabad, Pakistan

Code and data for the manuscript *"FH-StackNet: A Field-History Stacked Ensemble for Multi-Source Wheat Yield Estimation in Faisalabad, Pakistan"*.

FH-StackNet stacks CatBoost, XGBoost and ExtraTrees with a non-negative ridge meta-learner and a leakage-free field-history encoder.

## Repository structure

```
wheat-Yield/
├── README.md
├── requirements.txt
├── LICENSE
├── data/
│   └── WheatDataset.csv
├── notebooks/
│   └── FH_StackNet.ipynb
└── outputs/
    ├── figures/          # PNG figures (300 dpi)
    ├── tables/           # CSV and .rows.tex tables
    └── results_macros.tex
```

## Data

`data/WheatDataset.csv`: 805 records, 21 columns, 161 fields, seasons 2018-2022. One record lacks NDVI/DVI and is removed, leaving 804.

In the source file the `Latitude` and `Longitude` columns are swapped; the code relabels them.

Source: Ali et al. (2026), MS-YieldStackNet, *PeerJ Computer Science* 12: e3434, https://doi.org/10.7717/peerj-cs.3434 (article distributed under CC BY 4.0).

## Installation

```bash
git clone https://github.com/AsifHussainTech/wheat-Yield.git
cd wheat-Yield
pip install -r requirements.txt
```

## Usage

Open `notebooks/FH_StackNet.ipynb` in Jupyter or Google Colab and run all cells. Set the data path to `data/WheatDataset.csv` if needed.

## Validation protocols

| Protocol | Description | FH-StackNet NSE |
|---|---|---|
| A | Single 80/20 split (seed 42) | 0.52 |
| B | Ten random 80/20 splits (seeds 100-109) | 0.68 ± 0.06 |
| C | Unseen fields (GroupKFold) | 0.09 ± 0.16 |
| D | Leave-one-season-out | 0.36 ± 0.09 |

The model is useful where earlier yields of a field are available. It should not be applied to new fields without further evidence.

## License

Code: MIT License (see `LICENSE`). The dataset is not covered by the MIT License; cite its source (above) when reusing it.
