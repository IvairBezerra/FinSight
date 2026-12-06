# Copilot Instructions for FinPredInstruments

## Project Overview
This project focuses on financial data analysis and prediction using machine learning models. The primary data source is Yahoo Finance, accessed via the `yfinance` library. The project is implemented in Python and uses Jupyter Notebooks for interactive development.

### Key Features:
- Data extraction from Yahoo Finance (e.g., S&P 500 index).
- Data preprocessing and visualization.
- Machine learning modeling for financial predictions.

## Codebase Structure
- **`FinSight.ipynb`**: The main Jupyter Notebook containing the workflow for data extraction, preprocessing, and modeling.
- **`requirements.txt`**: Lists the Python dependencies required for the project.

## Developer Workflows

### Setting Up the Environment
1. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Ensure Jupyter Notebook is installed and accessible.

### Running the Notebook
1. Open the notebook:
   ```bash
   jupyter notebook FinSight.ipynb
   ```
2. Execute the cells sequentially to follow the workflow.

### Key Libraries Used
- `yfinance`: For financial data extraction.
- `pandas`, `numpy`: For data manipulation.
- `matplotlib`: For data visualization.
- `sklearn`: For machine learning modeling.

## Project-Specific Conventions
- **Data Extraction**: Use `yfinance.Ticker` to fetch data for specific financial instruments. Example:
  ```python
  df = yf.Ticker("^GSPC")
  df_hist = df.history(period="max")
  ```
- **Modeling**: Standardize data using `StandardScaler` before training models.

## Integration Points
- **Yahoo Finance**: The primary data source for financial data.
- **Jupyter Notebook**: Used for interactive development and visualization.

## Examples
### Extracting Data for S&P 500
```python
import yfinance as yf

df = yf.Ticker("^GSPC")
df_hist = df.history(period="max")
print(df_hist.head())
```

### Training a Linear Regression Model
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

# Example data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
model = LinearRegression()
model.fit(X_train, y_train)
```

## Notes for AI Agents
- Focus on the `FinSight.ipynb` notebook for the main workflow.
- Follow the conventions for data extraction and modeling as demonstrated in the notebook.
- Ensure compatibility with the libraries and versions specified in `requirements.txt`.

## Future Improvements
- Add more detailed documentation in the `README.md`.
- Include automated tests for the data extraction and modeling workflows.
