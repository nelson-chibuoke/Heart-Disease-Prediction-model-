# HEART DISEASE PREDICTION
This is a model that predicts if a patient has a heart disease or not. The dataset used was the UCI Heart Disease Data which was gotten from Kaggle. 

This is a Learning Project, not medical advice

## Findings
I dropped the `dataset` Column which represents 4 Hospitals from which the dataset was collected and formed and made this observation

| Metric | `dataset` Present | `dataset` Dropped |
|--------|-------------------|-------------------|
|Accuracy| 0.859 | 0.82|
|Precision| 0.85| 0.82|
|Recall| 0.91| 0.84|

Then the ran the mean of `num` to know the heart disease rate of each hospital and got 
|`dataset`| Heart Disease rate|
|---------|-------------------|
|Cleveland| 0.457237|
|Hungary| 0.361775|
|Switzerland| 0.934959|
|VA Long Beach| 0.745000|

And from this i learnt the fact that disease rates differed by hospital, so the model could use the hospital as a shortcut