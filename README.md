# ML Projects

A collection of beginner-friendly machine learning notebooks covering classification,
regression, exploratory data analysis, data preprocessing, and model evaluation.

The projects are implemented in Jupyter Notebooks and use commonly available Python
libraries such as pandas, NumPy, scikit-learn, matplotlib, seaborn, NLTK, and XGBoost.

## Projects

| Project | Main task | Notebook |
|---|---|---|
| Big Mart Sales Prediction | Predict product sales | [Big Mart Sales Prediction.ipynb](Big%20Mart%20Sales%20Prediction/Big%20Mart%20Sales%20Prediction.ipynb) |
| Car Price Prediction | Predict used car prices | [Car Price Prediction.ipynb](Car%20Price%20Prediction/Car%20Price%20Prediction.ipynb) |
| Credit Card Fraud Detection | Detect fraudulent transactions | [Credit Card Fraud Detection.ipynb](Credit%20Card%20Fraud%20Detection/Credit%20Card%20Fraud%20Detection.ipynb) |
| Diabetes Prediction | Predict diabetes status | [Diabetes Prediction.ipynb](Diabetes%20Prediction/Diabetes%20Prediction.ipynb) |
| Fake News Prediction | Classify news articles as real or fake | [Fake News Prediction.ipynb](Fake%20News%20Prediction/Fake%20News%20Prediction.ipynb) |
| Gold Price Prediction | Predict gold prices | [Gold Price Prediction.ipynb](Gold%20Price%20Prediction/Gold%20Price%20Prediction.ipynb) |
| Heart Disease Prediction | Predict heart disease risk | [Heart Disease Prediction.ipynb](Heart%20Disease%20Prediction/Heart%20Disease%20Prediction.ipynb) |
| House Price Prediction | Predict house prices | [House Price Prediction.ipynb](House%20Price%20Prediction/House%20Price%20Prediction.ipynb) |
| Loan Status Prediction | Predict loan approval status | [Loan Status Prediction.ipynb](Loan%20Status%20Prediction/Loan%20Status%20Prediction.ipynb) |
| Medical Insurance Cost Prediction | Estimate insurance charges | [Medical Insurance Cost Prediction.ipynb](Medical%20Insurance%20Cost%20Prediction/Medical%20Insurance%20Cost%20Prediction.ipynb) |
| Sonar-Mine-Rock Prediction | Classify sonar readings as rock or mine | [Rock Mine prediction.ipynb](Sonar-Mine-Rock-prediction/Rock%20Mine%20prediction.ipynb) |
| Wine Quality Prediction | Predict wine quality | [Wine Quality Prediction.ipynb](Wine%20Quality%20Prediction/Wine%20Quality%20Prediction.ipynb) |

## Requirements

- Windows, macOS, or Linux
- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.anaconda.com/miniconda/)
- Jupyter Notebook or JupyterLab

The repository includes an `environment.yml` file containing the project environment
configuration, including Python 3.12, Jupyter, scikit-learn, pandas, NumPy, and other
common data science packages.

## Installation

Clone the repository and enter the project folder:

```powershell
git clone https://github.com/minamonn70/ML-projects.git
cd ML-projects
```

Create the Conda environment:

```powershell
conda env create -f environment.yml
```

Activate it:

```powershell
conda activate ML_Projects
```

If the environment name differs in your Conda installation, list available environments
with:

```powershell
conda env list
```

Update an existing environment after changes to `environment.yml`:

```powershell
conda env update -f environment.yml --prune
```

## Running a Project

Start JupyterLab from the repository root:

```powershell
jupyter lab
```

Alternatively, start the classic Notebook interface:

```powershell
jupyter notebook
```

Open a project folder in Jupyter, then open the corresponding `.ipynb` file. Run the
cells in order by selecting **Run All** or using **Shift+Enter** for individual cells.

Example:

```powershell
cd "Heart Disease Prediction"
jupyter lab "Heart Disease Prediction.ipynb"
```

## Datasets

Several projects include their datasets in the project folder, for example:

- `Train.csv`
- `car data.csv`
- `diabetes.csv`
- `gld_price_data.csv`
- `heart_disease_data.csv`
- `loan_dataset.csv`
- `insurance.csv`
- `sonar data.csv`
- `winequality.csv`

Keep the CSV file and notebook in their existing folders. The notebooks expect relative
paths, so running them from the project folder helps avoid file-not-found errors.

Some notebooks may require an external dataset or provide instructions for downloading
it inside the notebook. Review the first cells of the notebook before running it.

## Typical Workflow

Most notebooks follow this general process:

1. Import the required Python libraries.
2. Load and inspect the dataset.
3. Explore data types and distributions.
4. Clean missing or inconsistent values.
5. Encode categorical features and scale or transform values when needed.
6. Split data into training and test sets.
7. Train a machine learning model.
8. Evaluate predictions using a suitable metric.

## Troubleshooting

### Conda environment is not found

Make sure the environment was created successfully:

```powershell
conda env create -f environment.yml
conda activate ML_Projects
```

### Jupyter cannot find packages

Confirm that Jupyter is using the correct kernel:

1. Open the notebook.
2. Choose **Kernel** in the Jupyter menu.
3. Select **Change Kernel**.
4. Choose the kernel associated with `ML_Projects`.

You can register the environment as a Jupyter kernel explicitly:

```powershell
python -m ipykernel install --user --name ML_Projects --display-name "Python (ML_Projects)"
```

### Dataset not found

Use Jupyter's terminal or notebook working directory to confirm that it is in the
repository or project folder that the notebook expects. For example:

```python
import os
print(os.getcwd())
```
