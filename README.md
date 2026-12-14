# Email Spam Detection Using Machine Learning

## 1. Project Explanation

This project uses Machine Learning and Natural Language Processing (NLP) to identify whether a message is Spam or Genuine (Ham).

## 2. Code Explanation

**Step 1: Import Libraries**

We import Python libraries such as Pandas, Matplotlib and Scikit-learn to perform data analysis, visualization and machine learning.

**Step 2: Load Dataset**

We load the SMS Spam Collection dataset, which contains messages labelled as Spam or Ham.

**Step 3: Data Preprocessing**

We remove missing values and convert text labels into numbers:
- Spam = 1
- Ham = 0

**Step 4: Train-Test Split**

We divide the dataset into 80% training data and 20% testing data. Training data teaches the model, while testing data checks its performance.

**Step 5: TF-IDF Vectorization**

TF-IDF converts text messages into numerical features so that the machine learning model can understand and process them.

**Step 6: Model Training**

We use the Multinomial Naive Bayes algorithm to train the model and classify messages as Spam or Genuine.

**Step 7: Model Evaluation**

We calculate accuracy and generate a classification report to evaluate the model's performance.

**Step 8: Confusion Matrix**

We use a confusion matrix to visualize correct and incorrect predictions.

**Step 9: User Input Prediction**

We allow users to enter a new message and check whether it is Spam or Genuine.

**Step 10: Save the Model**

We save the trained model and TF-IDF vectorizer using Joblib so they can be reused later.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF
- Multinomial Naive Bayes
- Matplotlib
- Seaborn
- Joblib

## 4. Important Concepts

- **Pandas:** Used to load and manage datasets.
- **TF-IDF:** Converts text into numerical features.
- **Naive Bayes:** A machine learning algorithm used for text classification.
- **Training:** Teaching the model using labelled data.
- **Testing:** Checking the model using unseen data.
- **Accuracy:** Measures the percentage of correct predictions.
- **Confusion Matrix:** Shows correct and incorrect predictions.

## 5. Project Working

1. Load the SMS dataset.
2. Preprocess the messages.
3. Convert text into numerical features using TF-IDF.
4. Train the Naive Bayes model.
5. Evaluate the model.
6. Enter a new message.
7. Predict whether the message is Spam or Genuine.

## 6. Conclusion

This project demonstrates how Machine Learning and NLP can be used to identify unwanted messages. It provides a simple automated approach to classifying messages as Spam or Genuine.

## 7. Short Interview Explanation

"My project is Email Spam Detection using Machine Learning. I used a labelled SMS dataset containing spam and genuine messages. First, I preprocessed the data and converted text into numerical features using TF-IDF. Then I trained a Multinomial Naive Bayes classifier to identify spam messages. Finally, I evaluated the model using accuracy, a classification report and a confusion matrix, and tested it with new user-entered messages."

**In one sentence:** This project uses Machine Learning to identify whether a message is spam or genuine based on its text content.
