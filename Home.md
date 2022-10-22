Welcome to the credit-card-fraud-detection- wiki!
                                                               CREDIT CARD FRAUD DETECTION
Note: 
There are still aspects of this kernel that will be subjected to changes. I've noticed a recent increase of interest towards this kernel so I will focus more on the steps I took and why I took them to make it clear why I took those steps.

Before we Begin:
     If you liked my work, please upvote this kernel since it will keep me motivated to perform more in-depth reserach towards this subject and will look for more efficient ways so that our models are able to detect more accurately both fraud and non-fraud transactions.
Introduction
      In this kernel we will use various predictive models to see how accurate they are in detecting whether a transaction is a normal payment or a fraud. As described in the dataset, the features are scaled and the names of the features are not shown due to privacy reasons. Nevertheless, we can still analyze some important aspects of the dataset. Let's start!

Our Goals:
   > Understand the little distribution of the "little" data that was provided to us.
   > create a 50/50 sub-dataframe ratio of "Fraud" and "Non-Fraud" transactions. (NearMiss Algorithm)
   > Determine the Classifiers we are going to use and decide which one has a higher accuracy.
   > Create a Neural Network and compare the accuracy to our best classifier.
   > Understand common mistaked made with imbalanced datasets.

Outline:
I. Understanding our data
a) [Gather Sense of our data](https://www.kaggle.com/code/janiobachmann/credit-fraud-dealing-with-imbalanced-datasets#gather)

II. Preprocessing
a) [Scaling and Distributing](https://www.kaggle.com/code/janiobachmann/credit-fraud-dealing-with-imbalanced-datasets#distributing)
b) [Splitting the Data](https://www.kaggle.com/code/janiobachmann/credit-fraud-dealing-with-imbalanced-datasets#splitting)

III. Random UnderSampling and Oversampling
a) [Distributing and Correlating]
b) [Anomaly Detection]
c) [Dimensionality Reduction and Clustering ]
d) [Classifiers]
f) [Oversampling with SMOTE]

IV. Testing
a) [Testing with Logistic Regression]
b) [Neural Networks Testing (Undersampling vs Oversampling)]

Correcting Previous Mistakes from Imbalanced Datasets:
    >  Never test on the oversampled or undersampled dataset.
    >  If we want to implement cross validation, remember to oversample or undersample your training data during cross-validation, not before!
    >  Don't use accuracy score as a metric with imbalanced datasets (will be usually high and misleading), instead use f1-score, precision/recall score or confusion matrix
