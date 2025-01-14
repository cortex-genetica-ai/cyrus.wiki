**CoxPHSurvivalAnalysis**

This is based on the Cox Proportional Hazards model, which assumes that the hazard function (risk of event) is proportional across groups over time.  

This is a semiparametric model and is a common baseline for survival analysis.  

**CoxnetSurvivalAnalysis** 

A regularised Cox Proportional Hazards model that combines Cox regression with Lasso, Ridge, or Elastic Net penalties. 
 
Suitable for high-dimensional data where feature selection or regularisation is needed.  

**IPCRidge**  

Inverse Probability of Censoring Weighted Ridge Regression adapts survival regression to handle censored data by using inverse probability weights.  

It is particularly useful for addressing nonrandom censoring in the Dataset. 

**SurvivalTree**  
A decision tree-based approach for survival analysis.

Captures nonlinear relationships in survival data but may not perform well without ensemble techniques.  

**HingeLossSurvivalSVM** 
 
A survival Support Vector Machine (SVM) optimized using a hinge loss function.  

Effective for linearly separable survival data and leverages SVM principles for survival analysis.
  
**FastKernelSurvivalSVM**
  
 A kernel-based survival SVM for handling nonlinearity in survival data.
  
Useful for datasets with complex relationships between predictors and survival time.
  
**FastSurvivalSVM**

It is designed to efficiently handle survival data using a Support Vector Machine (SVM) framework. 

This method is particularly suited for high-dimensional datasets. It leverages the principles of SVMs while addressing the challenges posed by censored survival data.

**MinlipSurvivalAnalysis** 
 
Stands for Minimum Lipschitz Survival Analysis. 
 
A less common method focuses on minimizing the Lipschitz constant of the survival function, ensuring smoothness and stability.  

**NativeSurvivalSVM**
  
 A variation of survival SVM, likely with a focus on native (or simplified) integration into a given framework for survival analysis.
  
 It may lack the scalability of kernel-based methods but could be faster in certain cases.
  
**RandomSurvivalForest (RSF)** 
 
An ensemble method based on Random Forests for survival analysis.  

It uses decision trees to handle nonlinearity and interactions in the data.  

Wellsuited for high-dimensional and complex survival datasets.  

**GradientBoostingSurvivalAnalysis**
  
Based on gradient boosting principles applied to survival data. 
 
Iteratively builds models to minimize survival-specific loss functions.
  
Typically outperforms Random Survival Forest in capturing subtle patterns. 
 
**Componentwise Gradient Boosting Survival Analysis**
  
A componentwise version of gradient boosting, where each step focuses on one predictor or feature at a time.
  
Useful for feature selection and handling high-dimensional data.  


















[Back to ToC](https://github.com/cortex-genetica-ai/cyrus/wiki/Cortex-Cognitive-Platform-User-Guide)