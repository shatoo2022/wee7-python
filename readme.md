# 📊 Data Analysis with Pandas & Matplotlib

A comprehensive data analysis tool that automatically loads, explores, analyzes, and visualizes CSV datasets using Python's pandas and matplotlib libraries.

## 🎯 Overview

This project provides a complete data analysis pipeline that:
- Loads and explores CSV datasets with robust error handling
- Performs comprehensive statistical analysis
- Creates professional visualizations
- Generates detailed insights and recommendations

Perfect for academic assignments, data science projects, or exploratory data analysis.

## 🚀 Features

### 📁 **Data Loading & Exploration**
- ✅ Robust error handling (file not found, parsing errors, empty files)
- ✅ Automatic data type detection
- ✅ Missing value analysis with visualizations
- ✅ Data quality assessment
- ✅ Automatic data cleaning (missing values, duplicates)

### 📈 **Statistical Analysis**
- ✅ Descriptive statistics for all numerical columns
- ✅ Correlation matrix with heatmap visualization
- ✅ Group analysis by categorical variables
- ✅ Outlier detection using IQR method
- ✅ Pattern identification and insights

### 📊 **Data Visualizations**
- ✅ **Line Chart**: Trend analysis (time-series or cumulative)
- ✅ **Bar Chart**: Categorical comparisons
- ✅ **Histogram**: Distribution analysis with statistical markers
- ✅ **Scatter Plot**: Relationship analysis with correlation coefficients

### 🔍 **Advanced Features**
- ✅ Adaptive to any CSV structure
- ✅ Professional plot styling and customization
- ✅ Comprehensive findings and observations
- ✅ Recommendations for further analysis
- ✅ Detailed documentation and comments

## 📋 Requirements

### Required Libraries
```python
pandas>=1.3.0
matplotlib>=3.3.0
seaborn>=0.11.0
numpy>=1.20.0
scikit-learn>=0.24.0  # For sample datasets
```

### Installation
```bash
# Install required packages
pip install pandas matplotlib seaborn numpy scikit-learn

# Or install from requirements.txt
pip install -r requirements.txt
```

## 🏃‍♂️ Quick Start

### 1. Prepare Your Data
- Place your CSV file named `train.csv` in the same directory as the script
- Ensure the CSV has proper headers and is formatted correctly

### 2. Run the Analysis

#### Option A: Python Script
```bash
python data_analysis.ipynb
```

#### Option B: Jupyter Notebook
1. Copy the code into Jupyter notebook cells
2. Run cells sequentially
3. View interactive outputs and visualizations

### 3. View Results
The script will automatically:
- Display dataset overview and statistics
- Show data quality assessment
- Generate all required visualizations
- Provide detailed insights and recommendations

## 📁 Project Structure

```
project-directory/
│
├── train.csv                 # Your dataset (required)
├── data_analysis.ipynb        # Main analysis script
├── README.md                # This file
└── outputs/                 # Generated visualizations (optional)
    ├── correlation_matrix.png
    ├── distribution_plots.png
    └── trend_analysis.png
```

## 📊 Sample Output

### Dataset Overview
```
Dataset shape: 1000 rows, 8 columns
Numerical columns (5): ['age', 'income', 'score', 'rating', 'price']
Categorical columns (3): ['category', 'region', 'status']
Missing values handled: 23
Duplicates removed: 5
```

### Key Insights
- **Strong Correlations**: Income ↔ Score (0.847)
- **Distribution**: Age follows normal distribution (mean: 35.2, std: 12.4)
- **Outliers**: 45 outliers detected in income column (4.5%)
- **Categories**: 'Premium' category shows highest average score (78.3)

## 🔧 Customization

### Modify Analysis Parameters
```python
# Change outlier detection sensitivity
IQR_MULTIPLIER = 1.5  # Default: 1.5, More sensitive: 1.0

# Adjust visualization settings
FIGURE_SIZE = (12, 8)  # Default: (10, 6)
COLOR_PALETTE = 'viridis'  # Options: 'viridis', 'husl', 'Set1'

# Control categorical limits
MAX_CATEGORIES = 10  # Limit categories in bar charts
```

### Add Custom Visualizations
```python
# Example: Add box plot
plt.figure(figsize=(10, 6))
df_clean.boxplot(column='numerical_column', by='categorical_column')
plt.title('Box Plot Analysis')
plt.show()
```

## 📋 Assignment Compliance

This project fulfills all requirements for typical data analysis assignments:

### ✅ Task 1: Data Loading & Exploration
- [x] Load CSV dataset with error handling
- [x] Display first/last rows with `.head()` and `.tail()`
- [x] Explore data structure with `.info()` and `.describe()`
- [x] Handle missing values appropriately
- [x] Clean dataset (duplicates, data quality)

### ✅ Task 2: Statistical Analysis
- [x] Compute descriptive statistics
- [x] Perform group analysis on categorical columns
- [x] Identify patterns and correlations
- [x] Document findings and insights

### ✅ Task 3: Data Visualization
- [x] Line chart showing trends over time
- [x] Bar chart comparing values across categories
- [x] Histogram showing distribution of numerical data
- [x] Scatter plot visualizing relationships between variables
- [x] Professional customization (titles, labels, legends)

## 🛠️ Troubleshooting

### Common Issues

#### File Not Found Error
```bash
❌ Error: train.csv file not found in the current directory.
```
**Solution**: Ensure `train.csv` is in the same folder as the script.

#### Import Error
```bash
ModuleNotFoundError: No module named 'pandas'
```
**Solution**: Install required packages using pip:
```bash
pip install pandas matplotlib seaborn numpy
```

#### Empty Dataset
```bash
❌ Error: The train.csv file is empty.
```
**Solution**: Verify your CSV file contains data and proper headers.

#### Memory Issues
For large datasets (>1GB), consider:
```python
# Load data in chunks
chunk_size = 10000
df = pd.concat([chunk for chunk in pd.read_csv('train.csv', chunksize=chunk_size)])
```

## 📈 Performance Optimization

### For Large Datasets
- **Sampling**: Analyze a representative sample for faster processing
- **Data Types**: Optimize column data types to reduce memory usage
- **Chunking**: Process data in smaller chunks for memory efficiency

```python
# Example optimizations
df['category'] = df['category'].astype('category')  # Save memory
sample_df = df.sample(n=10000, random_state=42)    # Analyze sample
```

## 🎓 Educational Value

This project demonstrates:
- **Data Science Workflow**: Complete pipeline from raw data to insights
- **Best Practices**: Error handling, code organization, documentation
- **Statistical Concepts**: Descriptive statistics, correlation, distribution analysis
- **Visualization Principles**: Appropriate chart types, professional styling
- **Python Proficiency**: Pandas operations, matplotlib customization

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional visualization types (box plots, violin plots)
- Advanced statistical tests (t-tests, ANOVA)
- Interactive visualizations with Plotly
- Export functionality for reports
- Configuration file support

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Pandas Development Team** - For the powerful data manipulation library
- **Matplotlib Contributors** - For comprehensive plotting capabilities  
- **Seaborn Developers** - For beautiful statistical visualizations
- **Scikit-learn Team** - For sample datasets and utilities

## 📞 Support

If you encounter issues or have questions:

1. **Check the Troubleshooting section** above
2. **Review error messages** carefully - they often contain the solution
3. **Verify your data format** - ensure proper CSV structure
4. **Update libraries** - use the latest versions of required packages

---

## 🔍 Example Usage

### Basic Analysis
```python
# Run complete analysis
python train_analysis.py
```

### Custom Dataset
```python
# Modify the filename in the script
df = pd.read_csv('your_custom_dataset.csv')
```

### Jupyter Integration
```python
# Load the script as a module
%run train_analysis.py

# Or import specific functions
from train_analysis import analyze_dataset
results = analyze_dataset('train.csv')
```

---

**Made with ❤️ for data enthusiasts and students**

*Happy Analyzing! 🎉*