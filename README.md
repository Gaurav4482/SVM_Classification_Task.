# Support Vector Machines (SVM) Classification

## Objective
This project demonstrates linear and non-linear classification using SVM on the Breast Cancer dataset.

## Steps
1. Loaded and preprocessed dataset.
2. Trained SVM with linear and RBF kernels.
3. Visualized decision boundaries (PCA 2D projection).
4. Tuned hyperparameters C and gamma using GridSearchCV.
5. Evaluated performance using cross-validation.

## Results
- Linear SVM Accuracy: 0.96
- RBF SVM Accuracy: 0.97
- Best Hyperparameters: {'C': 1, 'gamma': 'scale', 'kernel': 'rbf'}

## Files
- `svm_linear_model.pkl`, `svm_rbf_model.pkl` - Saved models
- `confusion_matrices.png` - Confusion matrices for both kernels
- `linear_boundary.png`, `rbf_boundary.png` - Decision boundaries (PCA)
- `best_params.txt` - Best parameters from GridSearchCV
- `cv_score.txt` - Cross-validation score

## Interview Questions & Answers
**1. What is a support vector?**
Points closest to the decision boundary, critical for defining the margin.

**2. What does the C parameter do?**
Controls trade-off between margin size and classification error.

**3. What are kernels in SVM?**
Functions that transform data into higher dimensions to make it separable.

**4. Linear vs RBF kernel?**
Linear: straight-line boundaries, RBF: curved boundaries.

**5. Advantages of SVM?**
Effective in high-dimensional spaces, robust to overfitting.

**6. Can SVMs be used for regression?**
Yes, using Support Vector Regression (SVR).

**7. When data is not linearly separable?**
Use kernel trick or soft margin.

**8. How is overfitting handled in SVM?**
Adjusting C, using regularization, and cross-validation.
