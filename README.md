# mlops-assignment-1

MlOps course Assignment

MLOps Assignment 1 – GitHub, MLflow Tracking \& Model Registration



Team Member:



M. Aun Ali (22F-3097)



Problem Statement \& Dataset Description



Problem Statement:

The goal of this assignment is to train and compare multiple machine learning models on the Iris dataset, track experiments using MLflow, monitor metrics, and register the best performing model in MLflow Model Registry.



Dataset:



Name: Iris Dataset



Source: scikit-learn (sklearn.datasets.load\_iris)



Description:



150 samples of iris flowers



4 features: sepal length, sepal width, petal length, petal width



3 classes: Setosa, Versicolor, Virginica



Project Structure



mlops-assignment-1/



data/ (dataset, optional)



notebooks/ (Jupyter notebooks)



model\_training.ipynb



src/ (scripts and reusable functions)



train\_models.py



models/ (saved trained models .pkl)



results/ (evaluation reports, plots, screenshots)



README.md (this documentation)



requirements.txt (dependencies)



Model Selection \& Comparison



Models Trained:



Logistic Regression Accuracy: 0.967 Precision: 0.970 Recall: 0.967 F1-Score: 0.967



Random Forest Accuracy: 0.900 Precision: 0.902 Recall: 0.900 F1-Score: 0.900



SVM Accuracy: 1.000 Precision: 1.000 Recall: 1.000 F1-Score: 1.000



Outputs Saved:



Models in models/



Classification reports in results/



Comparison table in results/model\_comparison.csv



Confusion matrix plots in results/



MLflow Tracking \& Logging



Steps Performed:



Created MLflow experiment: iris\_classification



Logged parameters and metrics for each model



Saved trained models as artifacts



MLflow UI Screenshots:



Save screenshots in results



Monitoring \& Model Registration



Observed all runs in MLflow UI



Selected Logistic Regression as the best model based on a combination of F1-score and generalization



Registered Logistic Regression in MLflow Model Registry



Name: Best\_Iris\_Model



Version: 1



Save screenshot of registered model in results/



Instructions to Run the Code



Clone the repository:

git clone https://github.com/Aun-Dev146/mlops-assignment-1.git

cd mlops-assignment-1



Install dependencies:

pip install -r requirements.txt



Run the notebook:

jupyter notebook notebooks/model\_training.ipynb



Start MLflow UI in a new terminal:

python -m mlflow ui

Open http://127.0.0.1:5000

&nbsp;to view experiments



Saved Results:



Models: models/



Evaluation reports and comparison table: results/



Screenshots of MLflow UI and registered model: results/



GitHub Repository Link



https://github.com/Aun-Dev146/mlops-assignment-1.git



Notes



Random seed = 42 is used for reproducibility.



All code is fully reproducible; trained models, evaluation reports, and plots are saved locally.



MLflow tracks all experiments automatically in mlruns/ (can be ignored in GitHub using .gitignore).



Logistic Regression was chosen as the best model and registered in MLflow.

