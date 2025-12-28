# Testing Purchasing Power Parity: USD/GBP Empirical Analysis

**Author:** Enis Seferi
**Institution:** University College Cork
**Course:** EC3213 - Money, Credit and Banking

## Overview

This project empirically tests Purchasing Power Parity (PPP) using monthly USD/GBP exchange rate data from October 2016 to March 2025.

## Project Structure

```
EC3213_Assignment_Seferi/
├── README.md                   # This file
├── main.qmd                    # Main Quarto document (research paper)
├── main.ipynb                  # Jupyter notebook version
├── _quarto.yml                 # Quarto configuration
├── apa.csl                     # APA citation style
│
├── code/
│   ├── dataload.ipynb         # Data collection & preprocessing
│   └── data/
│       ├── exchange_rates_us_uk.csv          # Daily USD/GBP rates
│       ├── fred_cpi_us_uk.csv                # US & UK CPI data
│       └── ppp_merged_usd_per_gbp.csv        # Final merged dataset
│
├── literature/
│   └── lit.bib                # Bibliography (BibTeX format)
│
├── Makros/
│   └── seminar_layout.tex     # LaTeX template for PDF
│
├── static/                     # Additional resources
│
└── _output/
    ├── main.pdf               # Compiled research paper (PDF)
    └── main.docx              # Word version
```

**Note:** The Python virtual environment (`.venv/`), build cache (`.quarto/`), and system files (`.DS_Store`) are excluded from this distribution but will be created automatically during setup.

## Requirements

### Software Dependencies
- **Python 3.8+** with the following packages:
  - `pandas`
  - `numpy`
  - `scipy`
  - `matplotlib`
  - `yfinance` (for data collection)
  - `fredapi` (for FRED data)

- **Quarto** (for rendering documents) - [Install here](https://quarto.org/docs/get-started/)
- **XeLaTeX** (for PDF compilation) - Included in TeX Live or MiKTeX

### Install Python Dependencies

```bash
# Create virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install required packages
pip install pandas numpy scipy matplotlib yfinance fredapi
```

## How to Run

### Option 1: Render the Full Paper (PDF)

```bash
# Navigate to project directory
cd "/path/to/EC3213_Assignment_Seferi"

# Activate virtual environment (if using one)
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Render to PDF
quarto render main.qmd
```

Output: `_output/main.pdf`

### Option 2: Run Data Collection (Optional)

If you want to refresh the data:

```bash
# Open Jupyter Lab or Jupyter Notebook
jupyter lab

# Open and run: code/dataload.ipynb
# This will:
# 1. Fetch latest USD/GBP data from Yahoo Finance
# 2. Fetch latest CPI data from FRED
# 3. Merge and save to code/data/
```

### Option 3 (easiest): Interactive Analysis (Jupyter Notebook)

```bash
# Open the converted notebook
jupyter lab main.ipynb

# Run cells interactively to:
# - Explore data
# - Modify regressions
# - Customize figures
```

### Option 4: Render to Multiple Formats

```bash
# Render to PDF
quarto render main.qmd --to pdf

# Render to Word
quarto render main.qmd --to docx

# Render to HTML
quarto render main.qmd --to html
```

## Data Sources

1. **Exchange Rates:** Yahoo Finance (ticker: GBPUSD=X)
   - Daily USD/GBP spot rates (Nov 2015 - Sep 2025)
   - Converted to monthly averages

2. **US CPI:** FRED database (series: CPIAUCSL)
   - Seasonally adjusted
   - Monthly frequency

3. **UK CPI:** FRED database (series: GBRCPIALLMINMEI)
   - Non-seasonally adjusted
   - Monthly frequency