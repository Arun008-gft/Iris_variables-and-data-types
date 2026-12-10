# Iris Dataset Analysis Using Python and Pandas

## Project Overview
This project performs basic data analysis using the Iris Flower Dataset. Python, Pandas, and Matplotlib are used to load, explore, and visualize the dataset in Google Colab.

## 1. Dataset Details
- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

### Dataset Columns

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal in cm |
| sepal_width | Width of the sepal in cm |
| petal_length | Length of the petal in cm |
| petal_width | Width of the petal in cm |
| class | Species of the Iris flower |

## 2. Tools and Technologies
- Python
- Google Colab
- Pandas
- Matplotlib

## 3. Data Loading and Exploration
The dataset is loaded using the Pandas library.

The following functions are used:
- `pd.read_csv()` – Loads the dataset.
- `df.head()` – Displays the first five rows.
- `df.shape` – Displays the number of rows and columns.
- `df.dtypes` – Displays the data types of each column.

## 4. Python Data Types
The project demonstrates six Python data types using examples from the dataset.

1. **Integer (int):** Total number of flowers.
2. **Float (float):** Average sepal length.
3. **String (str):** Flower species name.
4. **Boolean (bool):** Checks whether the average sepal length is greater than 5.
5. **List (list):** List of unique flower species.
6. **Dictionary (dict):** Stores flower dataset information.

## 5. Data Visualization

Four different charts are created using Matplotlib.

### 1. Bar Chart
Displays the number of flowers in each species.

### 2. Scatter Plot
Shows the relationship between petal length and petal width.

### 3. Line Chart
Displays changes in sepal length across flower samples.

### 4. Histogram
Shows the distribution of petal lengths.

## 6. Findings
- The dataset contains 150 flower samples and 5 columns.
- It contains three species: Setosa, Versicolor, and Virginica.
- Each species has 50 samples.
- Petal length and petal width generally increase together.
- Data visualization helps understand and compare different flower measurements.

## 7. How to Run the Project
1. Open Google Colab: https://colab.research.google.com/
2. Upload or open the project notebook.
3. Run all code cells in order.
4. View the dataset, Python data types, and visualizations.

## 8. Conclusion
This project demonstrates basic data analysis using Python and Pandas. It also shows how Matplotlib can create different charts to understand and visualize a dataset.

## Author
Created as a Python Data Analysis learning project.
