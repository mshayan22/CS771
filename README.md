# ML-PUF Modeling with Linear and Kernel Methods

This project investigates modeling **Multi-Level Physical Unclonable Functions (ML-PUFs)** using linear and kernel-based classifiers.

## Approach
- Designed a **93-dimensional feature space** using signed bits and pairwise interactions to linearize ML-PUF behavior.  
- Trained **Logistic Regression** and **Linear SVM** models with hyperparameter tuning (C, loss, tolerance, penalty).  
- Proposed a **degree-4 polynomial kernel** for SVM to handle XOR-induced non-linearity.

## Results
- Achieved **97% prediction accuracy** for ML-PUF responses using linear and kernel-based models.  
- Reconstructed **non-negative delay parameters** via constrained quadratic optimization, preserving model integrity.

## Technologies
- Python, scikit-learn, NumPy, SciPy
