a) Simplified description of the project
---------------------------------------
This project builds a machine learning–based star classification system using Gaia DR3 data. It processes astrophysical and photometric features (such as magnitudes, temperature, radius, luminosity, and color indices) to train models capable of predicting a star’s spectral type. The notebook includes data loading, preprocessing, visualization, model training (Logistic Regression, Naive Bayes, Random Forest, Histogram Gradient Boosting), evaluation, and hyperparameter tuning.

b) Instructions to use the program
----------------------------------
1. Ensure the data file `dataGaia.csv` is in the same directory as the notebook.
2. Open the notebook `starClassifier.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells in sequential order (Kernel -> Restart & Run All).
4. The notebook will load the dataset, perform preprocessing, train models, evaluate them, and display results.
5. No command-line execution is required; everything runs inside the notebook environment.

c) List of project-specific files
---------------------------------
- starClassifier.ipynb  (main project notebook)
- dataGaia.csv          (Gaia DR3 dataset used for training and testing)
- any generated plots or CSV outputs created during notebook execution

d) List of Python packages used
-------------------------------
- numpy
- pandas
- matplotlib
- seaborn
- sklearn (scikit-learn)
- warnings (standard library)
