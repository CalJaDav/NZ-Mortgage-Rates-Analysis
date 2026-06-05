# RBNZ Mortgage Term Strategy Analysis

This repository analyzes New Zealand mortgage interest rate strategies using RBNZ standard residential mortgage data.

## Files

- `analyse.ipynb` - Jupyter notebook containing the analysis and simulation.
- `hb20.xlsx` - source data file with historical mortgage rates.
- `requirements.txt` - Python dependencies required to run the notebook.
- `mortgage_term_strategy_analysis.md` - written summary of the analysis and results.

## Setup

1. Install Python 3.10+ or a compatible Python version.
2. Create a virtual environment if desired:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Running the Analysis

Open `analyse.ipynb` in Jupyter or VS Code and run the notebook cells.

If you are using Jupyter directly:

```powershell
python -m notebook
```

Then open `analyse.ipynb` in the browser.

## Updating the Data

The notebook expects the RBNZ mortgage rate file to be saved as `hb20.xlsx` in the repository root.

Fetch updated data from the RBNZ series page:

- https://www.rbnz.govt.nz/statistics/series/exchange-and-interest-rates/new-residential-mortgage-standard-interest-rates

Download the latest historical series or table file, then save it locally as `hb20.xlsx`. Ensure the file has the same structure as the original data used by the notebook:

- Date in the first column
- Floating and fixed term rate columns in the following order: `Floating`, `Capped`, `6_Month`, `12_Month`, `18_Month`, `24_Month`, `36_Month`, `48_Month`, `60_Month`

If the downloaded spreadsheet column names differ, update the schema definitions in `analyse.ipynb` before rerunning the notebook.

## Notes

- This analysis uses a Monte Carlo-style simulation to compare fixed-term and floating mortgage strategies across a long historical window.
- The summary document `mortgage_term_strategy_analysis.md` contains the written findings and tables.

## License

This repository is released under the MIT License. You are free to reuse, modify, and redistribute the code and documents, including for commercial use, provided you retain the copyright notice and include a copy of the license or a link to it.

When reusing or distributing this work please give appropriate credit by referencing the original repository or author, for example: "Data analysis and code adapted from the RBNZ Mortgage Term Strategy Analysis repository by Callum Davidson." 

