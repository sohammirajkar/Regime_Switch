# Regime Switch Detection Using Self-Supervised Learning

This project implements a Self-Supervised Learning (SSL) approach for detecting market regime switches, specifically focusing on liquidity regimes in financial markets.

## Overview

Market regimes represent distinct statistical behaviors of asset prices over time. Identifying these regimes is crucial for algorithmic trading, risk management, and portfolio optimization. This project uses self-supervised learning techniques to detect transitions between different market liquidity states without requiring labeled data.

## Features

- **Self-Supervised Learning Model**: Implements an SSL approach for unsupervised regime detection
- **Market Microstructure Analysis**: Utilizes Order Flow Imbalance (OFI), Bid-Ask Spread, and Volume Depth features
- **Real Market Data**: Integrates with Databento API for high-frequency E-mini S&P 500 futures data
- **PyTorch Implementation**: Uses PyTorch for deep learning model development

## Methodology

The approach involves:

1. **Data Ingestion**: Retrieving historical market data from Databento
2. **Feature Engineering**: Computing market microstructure features from raw order book data
3. **Tensor Creation**: Preparing data tensors for PyTorch training
4. **SSL Training**: Training the model to detect regime switches without labeled data

## Requirements

- Python 3.x
- PyTorch
- Databento API access
- Jupyter Notebook
- Required Python packages (pandas, numpy, etc.)

## Usage

Open and run the `SSL_RegimeSwitch.ipynb` notebook to train the model and detect market regime switches.

## Data Sources

- [Databento](https://databento.com/) - High-quality historical market data

## License

MIT License
