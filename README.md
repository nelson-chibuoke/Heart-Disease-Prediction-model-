# HEART DISEASE PREDICTION
This is a model that predicts if a patient has a heart disease or not. The dataset used was the UCI Heart Disease Data which was gotten from Kaggle. 

This is a Learning Project, not medical advice

## Test 1: TO know if `dataset` affected the model or not and was safe to drop 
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

## Test 2: Does `thal` matter
`thal` is mostly missing at two hospitals (about 90% at Hungary and 83% at VA Long Beach), so I tested whether it affects the model. I ran 5-fold cross-validation with and without `thal`. Both gave about 79% accuracy, so `thal` adds nothing and I dropped it. This also keeps the model usable, since most people don't have a thallium scan result to enter.

The 79% is lower than my earlier 82% because that figure came from a single train/test split. Cross-validation tests every patient once, so 79% is the more reliable estimate. Fold scores ranged from about 0.70 to 0.85.