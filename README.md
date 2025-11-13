Note: I encountered the following error while running my code:
MemoryError: Unable to allocate 9.20 GiB for an array with shape (100000, 98793) and data type bool
This happened because the array I’m working with is too large for my system’s available memory.


Regression Project 

In this part we use a dataset from a gaming company to predict the global success of games. The goal is to provide a data-driven strategy to the company to optimize development and marketing investments. 

Goal : 
Predict top video game’s global sales success based on features like Genre, Platform, Producer.., and explain the output to non-technical audience.

We tested two regression models
Linear Regression, simply showing the direct affect of each of the factors on the global sales of a video game.
KNN Regressor, which is a non-linear model where we predict sales based on the performance of similar games from the dataset. 

Output;
Global sales are highly skewed 
Highest sales is found affected mostly from genre and platform 


Classification Project 

In this part, a global bank uses a manual process to score customer credit risk. This process is prone to human error and can be influenced by employee bias. 

Goal: 
Model and replace the manual system with a faster and efficient model that standardizes the credit scoring process. 

We built and tested two models, 
Logistic Regression, where the model gives a score to every factor that affect the process. The bank can see the exact reason for every credit decision. 
KNN Classifier, accurate model used for comparison. 

Findings: 
The model predicts a customer’s credit score into three categories ( Poor, Standard,or Good)
Accuracy : 62% of customers are correctly categorized 
Precision: 63% of the customers the model predicts as Poor were actually poor.
44% of all the customers who were actually poor where found successfully.

Important Factors: 
The logistic regression model tells us which factors have biggest impact on a customer’s credit score.
Outstanding debt 
Delay in payment from due date 
Credit Mix (variety and type of credit amounts each customer holds)
Payment of minimum amount due 
The biggest predictor of credit risk is the payment behaviour of the customer ( delays and minimum payments )

