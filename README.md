Titanic Survival Prediction – Would You Have Survived?

Imagine being on the Titanic that fateful night. What were your chances of survival?
That’s exactly the question I explored using data science.

I took the Titanic passenger dataset, which contains details like ticket class, age, gender, family members onboard, and fare, and built a machine learning model to predict whether someone survived. About 38% of passengers survived, so the odds were already against most.

To prepare the data, I first cleaned it up, removing messy or irrelevant columns (like deck, which was mostly missing, and embarked, which added little value). Then, I grouped the data into numerical features (age, fare, family size) and categorical features (sex, ticket class, who the passenger was). Each group got its own preprocessing pipeline: filling in missing values, scaling numbers, and encoding categories.

With everything ready, I built two models:
A Random Forest Classifier (a powerful tree-based model)
A Logistic Regression model (a simpler, more interpretable one)

Both were tuned and tested using cross-validation. I then compared their predictions using confusion matrices and classification reports, which basically tell us how well the models separate survivors from non-survivors.
Both models performed well, but in slightly different ways. Random Forest captured complex relationships in the data, while Logistic Regression provided clearer insights into which features (like gender or class) influenced survival most.

This project wasn’t just about numbers; it was about storytelling with data. It’s fascinating to see how factors like being in first class or simply being a woman or child significantly increased survival odds. Behind every row in the dataset was a real human life, and that made the work even more compelling.
