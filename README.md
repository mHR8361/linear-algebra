# Linear Algebra Decompositions in Python

Clean, from-scratch educational implementations of core matrix decompositions in **Python** and **NumPy**, demonstrating the mathematical mechanics behind dimensionality reduction and spectral analysis.

## Included Scripts

| Script | Topic | Description |
| :--- | :--- | :--- |
| `SVD.py` | **Singular Value Decomposition (SVD)** | Computes $A = U \Sigma V^T$ step-by-step via $A^T A$, eigenvalues/eigenvectors, singular values, and matrix reconstruction verification. |
| `EigenDecomposition.py` | **Eigendecomposition** | Computes eigenvalues and eigenvectors of a square matrix and verifies diagonalization $A = Q \Lambda Q^{-1}$. |

## Requirements

- Python 3.8+
- `numpy`

## How to Run

```bash
git clone https://github.com/mHR8361/linear-algebra.git
cd linear-algebra
pip install numpy

python SVD.py
python EigenDecomposition.py
```
