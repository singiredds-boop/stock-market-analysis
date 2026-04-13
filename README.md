# Stock Market Technical Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-Data-Analysis-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Candlestick charts with RSI, MACD, Bollinger Bands, and automated buy/sell signal overlays.

## Tech Stack
yfinance,plotly,ta-lib,pandas

## Project Structure
```
stock-market-analysis/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/stock-market-analysis.git
cd stock-market-analysis
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
