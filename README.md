# Data Analytics and Visualization (DAV) – 12 Lab Experiments
This project contains 12 Jupyter Notebook programs and the datasets used for the DAV practical experiments.
Project contents
- notebooks/ – 12 separate Jupyter Notebook files (DAV_Lab_01.ipynb to DAV_Lab_12.ipynb).
- datasets/ – CSV datasets supplied with the project.
- DAV_Lab_01.ipynb to DAV_Lab_07.ipynb at the ZIP root – additional copies of the first seven notebooks.
Experiments
1. NumPy and Pandas basics
2. Exploratory Data Analysis (EDA)
3. Data visualization using Matplotlib and Seaborn
4. Data preprocessing: missing values and categorical encoding
5. Outlier detection and treatment using IQR and Z-score
6. Normalization, standardization, and PCA
7. Simple and multiple linear regression
8. Logistic regression
9. Decision tree classification
10. K-Means clustering
11. Hierarchical clustering
12. End-to-end data analytics mini project
Requirements
- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
Installation
Open a terminal in the project folder and install the required packages:
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
How to run
1. Extract the ZIP file.
2. Open a terminal in the extracted project folder.
3. Start Jupyter Notebook:
   jupyter notebook
4. Open the notebooks folder in the Jupyter file browser.
5. Open the required DAV_Lab_XX.ipynb file.
6. Run the cells from top to bottom using Run All or Shift + Enter.
Dataset notes
The datasets/ folder contains the CSV files supplied for the experiments. Some notebooks also generate small sample data directly in their code or use Scikit-learn's built-in datasets (Iris, Diabetes, and Breast Cancer). Those built-in datasets are downloaded neither from the internet nor from an external CSV during normal use; they are provided by the installed Scikit-learn package.

If a notebook reads a CSV using a relative path, run it from the extracted project structure and keep the datasets folder in its original location.
Troubleshooting
- If ModuleNotFoundError appears, install the missing package with python -m pip install package-name.
- If Jupyter is not recognized, run python -m pip install jupyter and then python -m jupyter notebook.
- Run notebook cells in order, starting from the first cell.
