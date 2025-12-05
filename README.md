What is Imbalanced Data?

Imbalanced data occurs when one class in a dataset has many more samples than the other(s).
Example: In fraud detection, 99% transactions are normal and only 1% are fraud.

Because of this imbalance:

The model becomes biased toward the majority class

Accuracy becomes misleading

Minority class (often more important) gets misclassified

🔸 Why is it a problem?

A model can get 99% accuracy by predicting “Not Fraud” every time — but it fails at the actual goal.

So, we need techniques to balance the dataset or adjust the model.

🔸 Five Techniques to Handle Imbalanced Data
1️⃣ Random Undersampling

What it does:
Removes samples from the majority class to match the minority class size.

Pros:

Fast and simple

Works well for very large datasets

Cons:

Can lose important information

Might underfit

2️⃣ Random Oversampling

What it does:
Duplicates samples from the minority class to balance the data.

Pros:

Easy to apply

No information is lost

Cons:

Can cause overfitting (repeated samples look identical)

3️⃣ SMOTE (Synthetic Minority Oversampling Technique)

What it does:
Creates synthetic (not duplicated) examples for the minority class by interpolating between neighbors.

Pros:

Better than random oversampling

Reduces overfitting

Cons:

Can create noisy samples

Might not work well with categorical data

4️⃣ ADASYN (Adaptive Synthetic Sampling)

What it does:
An improved version of SMOTE that generates more synthetic samples in harder-to-learn regions.

Pros:

Focuses on difficult minority cases

Improves decision boundaries

Cons:

May generate too many noisy samples

5️⃣ Class Weighting (Cost-Sensitive Learning)

What it does:
Instead of changing the data, it changes the penalty during training:
Misclassifying minority class → higher penalty
Misclassifying majority class → lower penalty

Available in: Logistic Regression, SVM, Random Forest, XGBoost, etc.

Pros:

No modification of data

Works well with many algorithms

Cons:

Might not fully solve extreme imbalance
