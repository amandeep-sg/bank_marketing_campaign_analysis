---
title: "Bank Telemarketing Campaign Analysis"
author: "Amandeep Singh Gujral"
date: "December 2026"
output: pdf_document
---

# Introduction

The goal of this study is to build the prediction model to identify whether a client reached out during the direct marketing campaign, will subscribe to the term deposit offered by the bank or not. The dataset is related with 17 direct marketing campaigns (phone calls) conducted between May 2008 and November 2010 of a Portuguese banking institution [[1]](#ref-1).

# Data Description

The dataset has 20 independent variables and 1 target variable. Out of 20 independent variables, there are 4 economic indicators which are applicable to a particular client.

| #   | Column               | Non-Null Count | Dtype   | Description                                                           |
| --- | -------------------- | -------------- | ------- | --------------------------------------------------------------------- |
| 0   | age                  | 41188 non-null | int64   | age                                                                   |
| 1   | job                  | 40858 non-null | str     | job type                                                              |
| 2   | marital              | 41188 non-null | str     | marital status                                                        |
| 3   | education            | 39457 non-null | str     | highest education/qualification                                       |
| 4   | default              | 32591 non-null | str     | has credit in default?                                                |
| 5   | housing              | 40198 non-null | str     | has housing loan?                                                     |
| 6   | loan                 | 40198 non-null | str     | has personal loan?                                                    |
| 7   | contact_type         | 41188 non-null | str     | contact communication type                                            |
| 8   | month                | 41188 non-null | str     | last contact month of year                                            |
| 9   | day_of_week          | 41188 non-null | str     | last contact day of the week                                          |
| 10  | duration             | 41188 non-null | int64   | last contact duration, in seconds                                     |
| 11  | c_reachouts          | 41188 non-null | int64   | number of contacts performed during this campaign and for this client |
| 12  | pdays                | 41188 non-null | int64   | number of days that passed by after the client was last contacted     |
| 13  | p_reachouts          | 41188 non-null | int64   | number of contacts performed before this campaign and for this client |
| 14  | p_outcome            | 41188 non-null | str     | outcome of the previous marketing campaign                            |
| 15  | emp_var_rate         | 41188 non-null | float64 | employment variation rate - quarterly indicator                       |
| 16  | cp_index             | 41188 non-null | float64 | employment variation rate - quarterly economic indicator              |
| 17  | cc_index             | 41188 non-null | float64 | consumer price index - monthly economic indicator                     |
| 18  | interest_rate        | 41188 non-null | float64 | consumer confidence index - monthly economic indicator                |
| 19  | employment_indicator | 41188 non-null | float64 | euribor 3 month rate - daily economic indicator                       |
| 20  | y                    | 41188 non-null | int64   | number of employees - quarterly economic indicator                    |

## Missing Values

From the above feature table, we can identify that following columns have missing values

1. job
2. education
3. default
4. housing
5. loan

The following nullity matrix of the above five variables show that there is a very weak relationship between missingness of the variables except for loan and hoising. The relationship between loan and housing missingness is 1, means if a client has not take home loan, then the client has not take personal loan or viceversa.

![nullity matrix](plots/nullity_matrix_1.jpg)

# Exploratory Data Analysis

In this section, we will dive deep to understand how the target variable is impacted by different independent variables. In addition, we will also build the understanding around the statistical properties of the continuous independent variables. The statisctical properties of continuous variables is below

|                      | count |      mean |      std |     min |     25% |     50% |     75% |     max |
| :------------------- | ----: | --------: | -------: | ------: | ------: | ------: | ------: | ------: |
| age                  | 41188 |   40.0241 |  10.4212 |      17 |      32 |      38 |      47 |      98 |
| duration             | 41188 |   258.285 |  259.279 |       0 |     102 |     180 |     319 |    4918 |
| campaign             | 41188 |   2.56759 |  2.77001 |       1 |       1 |       2 |       3 |      56 |
| pdays                | 41188 |   962.475 |  186.911 |       0 |     999 |     999 |     999 |     999 |
| p_reachouts          | 41188 |  0.172963 | 0.494901 |       0 |       0 |       0 |       0 |       7 |
| emp_var_rate         | 41188 | 0.0818855 |  1.57096 |    -3.4 |    -1.8 |     1.1 |     1.4 |     1.4 |
| cp_index             | 41188 |   93.5757 |  0.57884 |  92.201 |  93.075 |  93.749 |  93.994 |  94.767 |
| cc_index             | 41188 |  -40.5026 |   4.6282 |   -50.8 |   -42.7 |   -41.8 |   -36.4 |   -26.9 |
| interest_rate        | 41188 |   3.62129 |  1.73445 |   0.634 |   1.344 |   4.857 |   4.961 |   5.045 |
| employment_indicator | 41188 |   5167.04 |  72.2515 |  4963.6 |  5099.1 |    5191 |  5228.1 |  5228.1 |
| y                    | 41188 |  0.112654 | 0.316173 |       0 |       0 |       0 |       0 |       1 |
| log_age              | 41188 |   3.65697 |  0.25389 | 2.83321 | 3.46574 | 3.63759 | 3.85015 | 4.58497 |

## Demographic Analysis

### Age Vs Deposit Accepted(Y)

Clients withing the the age range of 20 to 60 constutite the major chunk. The following graphs shows that

1. The median age and the spread of the clients who subscribed vs who didnot subscriber is similar.
2. Most number of clients who were reached out were in the age bracket of 20 to 60

![exploratory analysis of age](plots/ea_age.jpg)

### Categorical Demographic Features

Undert this analysis, we shall be covering bar plot percentage client subscribed for the below categorical features

1. Job Type
2. Marital Status
3. Education
4. Contact Type

The observations of the analysis are as follow

1. Students and Retired clients subscriber most to the deposit servces
2. Client who are single subscriber to deposit services than others. There is no visible differance between clients who are married and who are divorsed
3. Illetrate clients subscribe the highest for deposit services followed by clients with university degrees
4. Clients who use cellular phones tend to subscribe to deposit more then the ones who use telephone

![exploratory analysis of categorical demographic features](plots/ea_categorical_demographic_features.jpg)

### Fiscal Features

We have analysed the percentage client's subscribed for the below features

1. default
2. housing
3. loan

The observations of the analysis are as follow

1. The clients with no credit default history subscriber for deposits
2. Marginal differance is observed across for clients with housing & personal loan and without housing & personal loan

![exploratory analysis of fiscal features](plots/ea_categorical_fiscal_features.jpg)

## Campaign Features

Undert this analysis, we shall be covering bar plot percentage client subscribed for the below categorical features

1. Month (of last contact)
2. Day of week (of last contact)
3. Previous campaign outcome
4. Past days from last contact

In addition, we will be observing duration of the contact with the client as well.

The observations of the analysis are as follow

1. Clients who subscribed had longer duration interaction
2. Clients who were contacts in the last month of the quarter have the highest subscribtion percentage
3. Clients who showed success in previous marketing campaign have the highest subscribtion percentage
4. Clients who were contacted multiple times in the 30 days have subscriber. Note: 999 means not contacted at all.
5. Clients contacted on Monday have low subscription success percentage vs others days

![exploratory analysis of campaign features](plots/ea_campaign_features.jpg)

### Reachouts

The following analysis show the percentage client subscirbed for number of reachouts before and after the campaign

The observations of the analysis are as follow

1. As the number of reachouts increase during the campaign, the percentage client subscirbed decreases. This can also mean that very few clients were reached out more than once.
2. As the reachout pre campaign increases, the the percentage client subscirbed increases and then platues.

![exploratory analysis of reachout features](plots/ea_reachouts_features.jpg)

## Socioeconomic Features

We have analysed the box plot of for the below features

1. emp_var_rate
2. cp_index
3. cc_index
4. interest_rate
5. employment_indicator

The observations of the analysis are as follow

1. interest_rate and employment_indicator have the discriminator power to differentiate between clients subscribed and not subscribed

![exploratory analysis of socioeconomic features](plots/ea_socioeconomic_features.jpg)

## Concilusion

Based on the observations of the exploratory data analysis, we will be moving ahead to feature engineering for the following independent features as they have the power to discriminate between clients subscribed and not subscribed

1. contact_type
2. default
3. duration
4. month
5. p_outcome
6. pdays
7. interest_rate
8. employment_indicator
9. c_reachouts
10. p_reachouts

# Feature Engineering

Based on the selected features, we have derived the following features which seamingly give relatively better discriminatory power

1. duration_per_reachout = duration/(c_reachouts + p_reachouts)
2. c_reachout_percent = c_reachouts/(c_reachouts + p_reachouts)
3. repeat_reachout = pdays != 999
4. last_month_qtr = month in ['mar', 'jun', 'sep', 'dec']
5. is_illiterate = education != 'illiterate'

The following graphs show the potential of the derived features. This make out total feature count to 15
![exploratory analysis of derived features](plots/ea_derived_features.jpg)

## Multicollinearity

We need to study the Multicollinearity among the 15 feature set. To do so, the 15 features were transformed into 31 features using

1. one hot encoding for nominal variables
2. scaling numerical variables

| Feature 1                         | Feature 2                         | Correlation ($r$) |
| :-------------------------------- | :-------------------------------- | :---------------: |
| `encoded__repeat_reachout_True`   | `encoded__p_outcome_success`      |     **0.95**      |
| `scaled__employment_indicator`    | `scaled__interest_rate`           |     **0.95**      |
| `encoded__month_jun`              | `encoded__last_month_qtr_True`    |     **0.88**      |
| `scaled__duration_per_reachout`   | `scaled__duration`                |     **0.81**      |
| `scaled__p_reachouts`             | `encoded__repeat_reachout_True`   |     **0.59**      |
| `scaled__c_reachout_percent`      | `scaled__p_reachouts`             |     **0.54**      |
| `scaled__p_reachouts`             | `encoded__p_outcome_success`      |     **0.52**      |
| `scaled__c_reachout_percent`      | `scaled__employment_indicator`    |     **0.49**      |
| `scaled__c_reachout_percent`      | `scaled__interest_rate`           |     **0.47**      |
| `scaled__interest_rate`           | `encoded__contact_type_telephone` |     **0.40**      |
| `encoded__contact_type_telephone` | `encoded__month_jun`              |     **0.38**      |
| `scaled__employment_indicator`    | `scaled__pdays`                   |     **0.37**      |
| `scaled__pdays`                   | `encoded__repeat_reachout_True`   |     **-1.00**     |
| `scaled__pdays`                   | `encoded__p_outcome_success`      |     **-0.95**     |
| `scaled__c_reachout_percent`      | `scaled__pdays`                   |     **-0.91**     |
| `scaled__p_reachouts`             | `scaled__pdays`                   |     **-0.59**     |
| `scaled__c_reachout_percent`      | `encoded__repeat_reachout_True`   |     **-0.54**     |
| `scaled__employment_indicator`    | `scaled__p_reachouts`             |     **-0.50**     |
| `scaled__c_reachout_percent`      | `encoded__p_outcome_success`      |     **-0.49**     |
| `scaled__interest_rate`           | `scaled__p_reachouts`             |     **-0.45**     |
| `scaled__employment_indicator`    | `encoded__repeat_reachout_True`   |     **-0.37**     |

Based on the analysis, we will be removing the following features of the original 15 to reduce multicollinearity

1. Month
2. p_reachouts
3. pdays
4. p_outcome
5. employment_indicator
6. duration_per_reachout
7. c_reachout_percent
8. c_reachouts

Removal and transformation of features results in 8 features. The multicollinearity graphs between 8 features is as follow

![correlation matrix](plots/collinearity_heatmap.jpg)

# Model Development

We will be using following four techniques to build the classification model based on the 8 features. For hyperparameter tuning, we will be using grid search cv=5.

1. Logistic Regression
2. Decision Tree
3. KNearest Neighbours
4. SVM

To reduce the computation load, models were trained on a smaller sample of 4119 records (10% of the full dataset) randomly selected

## Logistic Regression

The parameters tried were:

```
{
    'fit_intercept' :[True, False],
    'class_weight':[None, 'balanced'],
    'solver': ['lbfgs', 'liblinear', 'newton-cg', 'newton-cholesky', 'sag', 'saga']
}
```

Based on the above optimization, the best model parameters are as follow

1. class_weight: None
2. fit_intercept : True
3. solver: lbfgs

The best model accuracy scores and confusion matrix are as follow

- Train Accuracy: 0.9131373077960615
- Test Accuracy: 0.9053398058252428

![confusion matrix of logistic regression](plots/lr_confusion_matrix.jpg)

## Decision Tree

The parameters tried were:

```
{
    'criterion':['entropy', 'gini'],
    'splitter':['best', 'random'],
    'max_depth':np.linspace(1,5,5, dtype=int),
    'min_samples_split':np.linspace(2,10,9, dtype=int),
    'class_weight':[None, 'balanced'],
}
```

Based on the above optimization, the best model parameters are as follow

1. class_weight: None
2. criterion: entropy
3. max_depth: 4
4. min_samples_split: 2
5. splitter: best

The best model accuracy scores and confusion matrix are as follow

- Train Accuracy: 0.9182627461559212
- Test Accuracy: 0.9053398058252428

![confusion matrix of logistic regression](plots/dt_confusion_matrix.jpg)

## K Nearest Neighbour

The parameters tried were:

```
{
    'n_neighbors': np.linspace(1,50,5,dtype=int),
    'weights':['uniform', 'distance'],
    'metric':['euclidean', 'manhattan', 'cosine', 'minkowski'],
}
```

Based on the above optimization, the best model parameters are as follow

1. metric: manhattan
2. n_neighbors: 22
3. weights: uniform

The best model accuracy scores and confusion matrix are as follow

- Train Accuracy: 0.9228486646884273
- Test Accuracy: 0.9077669902912622

![confusion matrix of logistic regression](plots/knn_confusion_matrix.jpg)

## Support Vector Classifier

The parameters tried were:

```
[
    {
        'kernel': ['linear'],
        'class_weight': [None, 'balanced'],
    },
    {
        'kernel': ['rbf', 'sigmoid'],
        'gamma': ['scale', 'auto'],
        'class_weight': [None, 'balanced'],
    },
    {
        'kernel': ['poly'],
        'degree': [2, 3, 4,5,6,7,8,9,10],
        'gamma': ['scale', 'auto'],
        'class_weight': [None, 'balanced'],
    },
]
```

Based on the above optimization, the best model parameters are as follow

1. class_weight: None
2. degree: 10
3. gamma: scale
4. kernel: poly

The best model accuracy scores and confusion matrix are as follow

- Train Accuracy: 0.927974103048287
- Test Accuracy: 0.9053398058252428

![confusion matrix of logistic regression](plots/svm_confusion_matrix.jpg)

# Model Evaluation and Comparison

Following metrics has been used to compare the models

1. Train accuracy
2. Test accuracy
3. ROC-AUC

**Observation**
By comparing metrics in the following table, it is clear that the train and test accuracy of the KNN classifier has the highest among all the models, however the delta is marginal. The ROC-AUC score for decision tree model is the highest.

| Metric         | Logistic Regression                       | Decision Tree                             | K Nearest Neighbour                         | Support Vector Classifier                   |
| -------------- | ----------------------------------------- | ----------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| Train Accuracy | 0.9131373077960615                        | 0.9182627461559212                        | 0.9228486646884273                          | 0.9188022659832749                          |
| Test Accuracy  | 0.9053398058252428                        | 0.9053398058252428                        | 0.9077669902912622                          | 0.9053398058252428                          |
| ROC-AUC        | 0.91                                      | 0.93                                      | 0.91                                        | 0.78                                        |
| ROC-AUC Plot   | ![ROC-AUC LR Model](plots/lr_roc_auc.jpg) | ![ROC-AUC DT Model](plots/dt_roc_auc.jpg) | ![ROC-AUC KNN Model](plots/knn_roc_auc.jpg) | ![ROC-AUC SVM Model](plots/svm_roc_auc.jpg) |

# Conclusion

Based on the model comparison, we can see that the performance of all four models is more or less the same. Decision Tree truns out to outshine all due to the following factors

1. Highest ROC-AUC score
2. Faster training time
3. Comparable train and test accuracy in comparison to other models

Also, in the logistic regression we can see that some of the features impact positively(if predictor increase, probability of target event happening increases) and some negatively (if predictor increase, probability of target event happening decreases) to the outcome.

The top three features which impact positively are

1. repeat_reachout_true : Captured client was reached out more than once
2. duration: Duration of the last contact
3. last_month_qtr_true: Last contact was made in the last month of the quarter

The top three features which have impacted negatively to the outcome are

1. is_illiterate_true: Captured if the client is illiterate.
2. interest_rates: Higher the interest rates implies lower the saving rate hence low subscription to term deposit
3. contact_type_telephone: Captures if the client was contacted has telephone or not. Client who use mobile are more likely to subscribe.

# Citations

<a id="ref-1"></a>[1]: Moro, S., P. Rita, and P. Cortez. 2014. Bank Marketing. UCI Machine Learning Repository. <https://doi.org/10.24432/C5K306>.
