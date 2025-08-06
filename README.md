# Stock Price Prediction using LSTM

A machine learning project that uses Long Short-Term Memory (LSTM) neural networks to predict Microsoft stock prices based on historical data.

## 📊 Project Overview

This project implements a time series prediction model using LSTM (Long Short-Term Memory) networks to forecast stock prices. The model is trained on Microsoft stock data from 2013-2018 and can predict future stock prices based on historical patterns.

## 🚀 Features

- **LSTM Neural Network**: Deep learning model specifically designed for time series data
- **Data Visualization**: Comprehensive plots showing stock price trends, volume analysis, and correlation heatmaps
- **Data Preprocessing**: Standardization and sliding window approach for time series data
- **Model Evaluation**: Performance metrics including MAE (Mean Absolute Error) and RMSE (Root Mean Square Error)
- **Interactive Plots**: Visual comparison of actual vs predicted stock prices

## 📁 Project Structure

```
Stock_prediction_using_LSTM/
├── main.py                 # Main application file
├── MicrosoftStock.csv      # Historical stock data
├── README.md              # Project documentation
├── .gitignore             # Git ignore file
└── .venvlstm/            # Virtual environment
```

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd Stock_prediction_using_LSTM
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv .venvlstm

   # On Windows
   .venvlstm\Scripts\activate

   # On macOS/Linux
   source .venvlstm/bin/activate
   ```

3. **Install required packages**
   ```bash
   pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
   ```

## 📈 Data

The project uses Microsoft stock data (`MicrosoftStock.csv`) containing:

- **Date**: Trading date
- **Open**: Opening price
- **High**: Highest price of the day
- **Low**: Lowest price of the day
- **Close**: Closing price
- **Volume**: Trading volume
- **Name**: Stock symbol (MSFT)

## 🧠 Model Architecture

The LSTM model consists of:

- **Input Layer**: 60-day sliding window of stock prices
- **LSTM Layer 1**: 64 units with return sequences
- **LSTM Layer 2**: 64 units without return sequences
- **Dense Layer**: 128 units with ReLU activation
- **Dropout Layer**: 50% dropout for regularization
- **Output Layer**: 1 unit for price prediction

## 🚀 Usage

1. **Run the main script**

   ```bash
   python main.py
   ```

2. **The script will:**
   - Load and visualize the stock data
   - Preprocess the data using StandardScaler
   - Create training and test datasets (80/20 split)
   - Train the LSTM model for 20 epochs
   - Generate predictions and evaluate performance
   - Display interactive plots

## 📊 Output

The script generates several visualizations:

- **Price Trends**: Open and close prices over time
- **Volume Analysis**: Trading volume patterns
- **Correlation Heatmap**: Feature correlations
- **Prediction Plot**: Actual vs predicted stock prices

Performance metrics are displayed:

- **MAE**: Mean Absolute Error
- **RMSE**: Root Mean Square Error

## 🔧 Technical Details

### Data Preprocessing

- **Standardization**: Data is scaled using StandardScaler
- **Sliding Window**: 60-day lookback window for time series prediction
- **Train/Test Split**: 80% training, 20% testing

### Model Configuration

- **Optimizer**: Adam
- **Loss Function**: Mean Absolute Error (MAE)
- **Metrics**: Root Mean Squared Error (RMSE)
- **Batch Size**: 32
- **Epochs**: 20

### Key Libraries Used

- **TensorFlow/Keras**: Deep learning framework
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning utilities
- **Matplotlib/Seaborn**: Data visualization



