Spam Mail Detector – NLP & Machine Learning

📩 Overview

The Spam Mail Detector is a machine learning application designed to automatically classify text messages into two categories: SPAM and HAM (Genuine Messages).

The project uses Natural Language Processing (NLP) techniques to process message text and extract meaningful features. TF-IDF (Term Frequency–Inverse Document Frequency) converts text into numerical representations, which are then analyzed using a Multinomial Naive Bayes classifier.

An interactive Streamlit interface allows users to enter custom messages and instantly view the predicted classification.

🎯 Project Objective

The main objective is to develop an intelligent spam detection system that identifies unwanted or suspicious messages using machine learning.

The project aims to:

- Understand and preprocess text data.
- Apply NLP techniques for text classification.
- Extract meaningful features using TF-IDF.
- Train a supervised machine learning classifier.
- Evaluate model performance using classification metrics.
- Develop an interactive interface for real-time message testing.

✨ Key Features

1. Text Preprocessing

- Clean and normalize message text.
- Prepare text for machine learning.
- Convert messages into a suitable representation.

2. TF-IDF Feature Extraction

- Convert text messages into numerical feature vectors.
- Identify important words based on their frequency and distribution.
- Reduce the influence of commonly occurring words.

3. Machine Learning Classification

- Implements the Multinomial Naive Bayes algorithm.
- Learns patterns from labelled messages.
- Classifies incoming messages as SPAM or HAM.

4. Interactive Streamlit Interface

- Enter custom messages.
- Test sample spam and genuine messages.
- Display classification results clearly.
- Provide a simple and user-friendly experience.

5. Model Evaluation

Evaluates the classifier using:

- Accuracy
- Precision
- Recall
- F1-score

📊 Dataset Description

Dataset: SMS Spam Collection Dataset

The dataset contains 5,572 labelled messages categorized into:

- HAM: Genuine messages.
- SPAM: Unwanted or promotional messages.

Dataset Distribution

Category| Description
Total messages| 5,572
Training samples| 4,457
Testing samples| 1,115

The dataset is divided into training and testing sets to evaluate the model on unseen messages.

🛠️ Technology Stack

Technology| Purpose
Python| Core programming language
Pandas| Data manipulation
NumPy| Numerical operations
Scikit-learn| Machine learning
NLP| Text processing
TF-IDF| Feature extraction
Multinomial Naive Bayes| Classification
Streamlit| Interactive web interface
Git & GitHub| Version control

⚙️ System Workflow

The project follows an end-to-end machine learning pipeline:

       SMS DATASET
            |
            v
    TEXT PREPROCESSING
            |
            v
      TRAIN / TEST
            |
            v
     TF-IDF VECTORIZER
            |
            v
   MULTINOMIAL NAIVE BAYES
            |
            v
      MODEL EVALUATION
            |
            v
     STREAMLIT INTERFACE
            |
            v
       SPAM / HAM

🧠 Methodology

1. Dataset Loading

Load the SMS Spam Collection dataset and inspect its labelled messages.

2. Text Preprocessing

Clean and normalize the message content before feature extraction.

3. Train-Test Split

Divide the dataset into training and testing samples to evaluate model generalization.

4. TF-IDF Vectorization

Apply TF-IDF to transform text messages into numerical feature vectors.

5. Model Training

Train a Multinomial Naive Bayes classifier using the extracted features.

6. Prediction

Use the trained model to classify custom messages into SPAM or HAM.

7. Performance Evaluation

Calculate accuracy, precision, recall, and F1-score to assess classification performance.

📁 Project Structure

Spam-Mail-Detector/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── README.md
│
└── dataset/
    └── spam.csv

The structure above is a suggested repository layout; adjust it to match the actual files in your implementation.

🚀 Installation and Execution

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/Spam-Mail-Detector.git

2. Navigate to the Project Directory

cd Spam-Mail-Detector

3. Install Dependencies

pip install -r requirements.txt

4. Run the Application

streamlit run app.py

💻 Sample Predictions

Example 1: Spam Message

Input:

"Congratulations! You have won a free prize. Click now!"

Expected classification: SPAM

Example 2: Genuine Message

Input:

"Hey, are we meeting tomorrow at the college?"

Expected classification: HAM

📈 Results and Evaluation

The project evaluates the classification model using:

- Accuracy – Overall correctness of predictions.
- Precision – Proportion of predicted spam messages that are actually spam.
- Recall – Proportion of actual spam messages successfully detected.
- F1-score – Balance between precision and recall.

The model is evaluated using 4,457 training samples and 1,115 testing samples.

Actual evaluation scores should be added from the final model execution.

🌟 Advantages and Applications

- Automated spam message classification.
- Reduces manual message checking.
- Lightweight and efficient machine learning pipeline.
- Supports custom message testing.
- Useful for SMS filtering and academic demonstrations.
- Can serve as a foundation for more advanced email filtering systems.

🔮 Future Enhancements

- Integration with Gmail and other email platforms.
- Deep learning-based text classification.
- Transformer-based NLP models.
- Detection of phishing messages and suspicious links.
- Multilingual spam detection.
- Real-time spam monitoring.
- Explainable AI for identifying suspicious message patterns.

🏁 Conclusion

The Spam Mail Detector demonstrates how Natural Language Processing and supervised machine learning can be combined to identify unwanted messages.

By integrating TF-IDF feature extraction with a Multinomial Naive Bayes classifier, the project provides a practical text-classification solution through an interactive Streamlit interface.

It demonstrates an end-to-end machine learning workflow involving data preparation, feature extraction, model training, evaluation, and deployment.

---

👨‍💻 Project Information

Project Name: Spam Mail Detector

Domain: Artificial Intelligence & Machine Learning

Subdomain: Natural Language Processing

Algorithm: Multinomial Naive Bayes

Feature Extraction: TF-IDF

Interface: Streamlit

Dataset: SMS Spam Collection