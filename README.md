# Loan default prediction.
## Practical data science.
ML solution to predict HELOC loan defaults, aiming to reduce financial risk, minimize bias, and cut costs. Focuses on selecting the best-performing, interpretable model through hyperparameter tuning to optimize decision-making in banking workflows.

## Executive summary
Given that the consumer credit department is aiming to simplify the decision-making process for home equity lines of credit (HELOC) to be accepted, we are providing in this document the results of a comprehensive analysis and a posible solution.  

The proposal in this document is to adopt a decision tree model for the prediction of defaulting customers during the HELOC approval process while providing a clear set of rules that can explain the prediction and, ultimately, the decision over the application. The model will also help reduce the human bias introduced in the approval process by the manual intervention of the underwriting officers. The model will be based on the data obtained via the existing loan underwriting process from recent applications that have been approved; that data contains baseline and loan performance information. The model is tuned to focus on reducing false negatives (predicting the customer won’t default when, in reality, the customer defaulted).  

Finally, we are providing in this document the risks associated with the current performance of the model, and recommendations to implement it as part of the origination and approval process currently in production, along with insights to take advantage of the current market growth while improving the market share by implementing origination automation, improving data utilization, and revamping product and customer segmentation.

## Solution summary
Different logistic regression models were explored as part of the possible options for the final solution [Table1]. Decision tree and random forest classifier, which are more robust to handle outliers and missing values, were also explored, being a tuned decision tree model the final solution selected since it was the one with the best performance reducing false negatives (predicting the customer won’t default when, in reality, the customer defaulted) while having, compared to the other models, a similar performance in terms of reducing false positives (predicting the customer will default when, in reality, the customer didn’t default) and predicting correctly a good fraction of the total observations. The model was tuned balancing the weight of the values in the target variable (i.e. if a customer defaulted or not), a maximum depth of 6 decision levels, and a minimum of 20 samples left on any decision split.

[Table1]: Performance metrics comparison table
| Model | Train_Accuracy | Test_Accuracy | Train_Recall | Test_Recall | Train_Precision | Test_Precision |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Logistic regression | 81.02% | 79.75% | 7.59% | 5.91% | 62.63% | 64.71% |
| KNN | 85.59% | 81.32% | 34.88% | 23.12% | 80.51% | 64.18% |
| Decision tree | 100.00% | 86.07% | 100.00% | 60.75% | 100.00% | 68.69% |
| ***Tuned decision tree*** | *83.99%* | ***81.66%*** | *86.41%* | ***79.30%*** | *55.90%* | ***54.03%*** |
| Random forest | 100.00% | 92.23% | 100.00% | 69.09% | 100.00% | 91.46% |
| Random forest class weight | 100.00% | 91.11% | 100.00% | 65.32% | 100.00% | 89.01% |
| Tuned random forest | 88.33% | 87.58% | 78.34% | 73.39% | 67.37% | 68.94% |

![Figure representing the interpretability of the decision tree rules](image.png) While the tuned random forest model also performed well, even better than the decision tree model in terms of the fraction of correctly predictions from the total observations, and handling false positives, the latter was selected due to the clear set of rules that can explain the prediction (i.e. interpretability) and the fact that the tuned decision tree performed better in reducing false negatives.

The following figures present a visualization of the prediction. The first image has the proportion of customers who didn’t default (class 0) and customers who defaulted
(class 1) paying their loans. The original proportion is 80:20. ![Original dataset](image-1.png)

The model was successful in capturing a bigger proportion of customers that didn’t default versus those that defaulted. We can observe that the proportion for the model is 70:30, which might be explained by the weight added to class 1 and the focus on the performance reducing false negatives.
| Training data predictions | Testing data predictions |
| ----------- | ----------- |
| ![Training data predictions](image-2.png) | ![Testing data predictions](image-3.png) |

Logistic regression models didn’t perform well, possibly due to a non-linear-separable distribution and the skew in the data, even when treating outliers and missing values.  