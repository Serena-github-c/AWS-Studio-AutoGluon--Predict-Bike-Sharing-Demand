# Report: Predict Bike Sharing Demand with AutoGluon Solution

## Initial Training
### What did you realize when you tried to submit your predictions? What changes were needed to the output of the predictor to submit your results?
Whren trying to submit my predictions, i realized i had not defined 'submission' correctly, and needed to use the df_train and read from the submissionSample.csv to match its format

### What was the top ranked model that performed?
The top-ranked model was the WeightedEnsemble_L3, based on the fit_summary(), after dividing the datetime column into 3 columns,with a score of 0.65894(lowest)

## Exploratory data analysis and feature creation
### What did the exploratory analysis find and how did you add additional features?
I created histograms of the dataframes to see the distrubution of different features. To develop additional features, we split the datetime dataset into day, hour and month, so the model can use each one of these features separately to make predictions

### How much better did your model preform after adding additional features and why do you think that is?
The model score decreased (the error) meaning that the model performance improved after the addition of new features. That is because we are dividing the datetime feature into 3, each providing insight to the model, and because bike usage varies by month and day, so it's more valuable than datetime. Adding features decreased the score from 1.75383 to 0.65894.

![Screenshot-kaggle-submissions.png](img/Screenshot-kaggle-submissions.png)



## Hyper parameter tuning
### How much better did your model preform after trying different hyper parameters?
It performed better and reached a score of 1.43630, compared to the first model with a score of 1.75746, with a difference of 0.32116. This is beacause Autogluon searched for better parameters to train different models and improve predictions.

### If you were given more time with this dataset, where do you think you would spend more time?
I would try to create new features by combining current one, study the correlation and mutual information score, and extract feature importance. 

### Create a table with the models you ran, the hyperparameters modified, and the kaggle score.
|model|hpo1|hpo2|hpo3|score|
|--|--|--|--|--|
|initial|default|-|-|1.75746|
|add_features|default|-|-|0.65894|
|hpo|GBM|RF|hyperparameter_tune_kwargs='auto'|1.11296|



### Create a line plot showing the top model score for the three (or more) training runs during the project.


![model_train_score.png](img/model_train_score.png)

### Create a line plot showing the top kaggle score for the three (or more) prediction submissions during the project.


![model_test_score.png](img/model_test_score.png)

## Summary
In this project, we are predicting the price of a bike using AutoGluon Tabular Prediction with different approaches. 
- First: using the dataset as it is
- Second: creating new features by splitting the datetime into 3 columns
- Third: by tuning the hyperparameters of Autogluon. <br>
