# Human Activity Recognition from Smartphone Sensors

ITCS 3156 course project (solo). Classifies six activities (walking, walking upstairs, walking downstairs, sitting, standing, laying) from the 561 engineered features in the UCI HAR dataset, comparing logistic regression, random forest and an RBF SVM, with subject-wise cross-validation.

## Files
- `har_project_executed.ipynb`: full pipeline with outputs (EDA, preprocessing, models, evaluation).
- `requirements.txt`: Python packages.

## Data
Not included. Download "Human Activity Recognition Using Smartphones" from the UCI Machine Learning Repository:
https://archive.ics.uci.edu/dataset/240/humanactivityrecognitionusingsmartphones

Direct zip: https://archive.ics.uci.edu/static/public/240/human+activity+recognition+using+smartphones.zip

Unzip so the folder `UCI HAR Dataset/` sits next to the notebook (or set the `HAR_DIR` environment variable to its parent folder).

## Run
```
pip install -r requirements.txt
jupyter notebook har_project_executed.ipynb
```

## Citation
Anguita, Davide, et al. "A Public Domain Dataset for Human Activity Recognition Using Smartphones." 21th European Symposium on Artificial Neural Networks, Computational Intelligence and Machine Learning (ESANN), 2013.
