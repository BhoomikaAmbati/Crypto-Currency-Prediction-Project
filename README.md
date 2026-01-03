# Cryptocurrency Price Prediction Using ML and Python

This project is a **Streamlit web app** that allows users to predict the future price of cryptocurrencies using **machine learning models**. It fetches real-time historical market data from the **CoinGecko API**, visualizes it, and applies different ML models such as **Linear Regression (automated), Manual Regression (calculated from scratch), and Random Forest Regressor** to forecast future prices.

The app also includes a simple **login interface**, interactive visualizations, and model comparison based on **Mean Squared Error (MSE)** for accuracy evaluation.

***

### Features

- **User Authentication**: Simple login with name, email, and contact.
- **Real-time Crypto Data**: Fetches historical prices using the CoinGecko API.
- **Interactive Visualizations**: Line charts and scatter plots of price history.
- **Machine Learning Predictions**:
    - Automated **Linear Regression** with normalized features.
    - Manual **Linear Regression** (implemented from scratch).
    - **Random Forest Regressor** for non-linear patterns.
- **Diagnostics and Error Metrics**: Displays slope, intercept, coefficients, and Mean Squared Error.
- **Model Comparison**: Compare Linear Regression vs Random Forest to determine the more accurate predictor.

***

### Technologies Used

- **Python**
- **Streamlit** (App framework)
- **Pandas \& NumPy** (Data processing)
- **Matplotlib** (Visualization)
- **scikit-learn** (ML models \& metrics)
- **CoinGecko API (pycoingecko)** (Crypto data retrieval)

***

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ArchanaK2611/Cryptocurrency_price_prediction_using_ML_and_Python.git
cd Cryptocurrency_price_prediction_using_ML_and_Python
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

Example `requirements.txt`:

```
streamlit
pandas
pycoingecko
scikit-learn
matplotlib
numpy
```

3. Run the application:

```bash
streamlit run app.py
```


***

### Usage

1. **Login** with Name, Email, and Contact.
2. **Select a cryptocurrency** from the dropdown list (data fetched from CoinGecko).
3. **Enter the number of past days** of historical data you want (e.g., 30, 60, 90).
4. Fetch and visualize the historical price chart.
5. **Predict price**: Choose between Automated Linear Regression, Manual Linear Regression, or Random Forest Regressor.
6. **Compare Models** to see which one performs better based on Mean Squared Error.

***

### Example Prediction Flow

- Select *Bitcoin* → Fetch last *60 days* → See price chart → Enter *7* (days into the future) → Click *Predict using Random Forest* → Get predicted price with accuracy evaluation.

***

### Screenshots (optional for your GitHub README)

- Login page
- Coin selection dropdown
- Price history chart
- Prediction results with ML metrics

***

### Future Enhancements

- Add support for deep learning models like **LSTMs** for time series prediction.
- Allow multiple coin comparisons at once.
- Save user sessions \& prediction history.
- Improve UI/UX with more modern charts (Plotly).

***

### Disclaimer

This project is built for **educational purposes only**. The predictions are based on simplified machine learning models and **should not be considered as financial advice**. Please do your own research before making any investment decisions.

***



