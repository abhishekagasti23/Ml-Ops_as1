MlOps Assignment 1

# Overview
This project predicts Boston house prices using two models:
- DecisionTreeRegressor
- KernelRidge
Both models are trained using a common helper module (`misc.py`) and run automatically via
GitHub Actions on pushes to `kernelridge`.
#Run Locally

```bash
conda create -n MlOps1 python=3.9 -y
conda activate MlOps1
pip install -r requirements.txt
python train.py
python train2.py