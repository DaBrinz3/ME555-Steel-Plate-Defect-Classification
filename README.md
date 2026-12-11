# ME 555 – Steel Plate Defect Classification

## Project Overview
This project investigates machine learning methods for classifying seven types of steel plate defects, emphasizing model performance and the physical characteristics of each fault type.

## Models
- Logistic Regression (baseline)
- Decision Tree
- Random Forest

## Dataset
[UCI Steel Plates Faults Dataset](https://archive.ics.uci.edu/dataset/198/steel+plates+faults)

## Project Structure
- `data/` – Original dataset
- `notebooks/` – Data analysis and machine learning
- `figures/` – Generated visualizations
- `results/` – Model evaluation results
- `report/` – Final report

## Environment Setup
```bash
py -m venv .venv
```

Activate the environment in Windows PowerShell:
```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:
```bash
python -m pip install -r requirements.txt
```

## Author
Brinley Jordan | Duke University  
ME 555 – AI for Materials Science | Fall 2026