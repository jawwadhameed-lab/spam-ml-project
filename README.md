\# 📩 Spam Detection using Machine Learning (NLP)



\## 📌 Project Overview

This project is a Machine Learning and Natural Language Processing (NLP) application that classifies text messages as Spam or Not Spam (Ham).  

The system uses TF-IDF vectorization and a Multinomial Naive Bayes model to achieve high accuracy in spam detection.



This project demonstrates a complete ML pipeline including data preprocessing, feature extraction, model training, evaluation, and model deployment preparation.



---



\## 🎯 Objectives

The main objectives of this project are:



\- To analyze the SMS Spam dataset

\- To preprocess and clean text data

\- To convert text into numerical features using TF-IDF

\- To train a Machine Learning model for spam classification

\- To evaluate model performance using multiple metrics

\- To save the trained model for future predictions

\- To create a professional GitHub-ready ML project



---



\## 📊 Dataset Description

Dataset used: SMS Spam Collection Dataset  



The dataset contains two columns:



\- label: Message category (ham or spam)

\- message: Text message content



Target variable:

\- ham = 0 (Not Spam)

\- spam = 1 (Spam)



---



\## ⚙️ Data Preprocessing

The following preprocessing steps were performed:



\- Label encoding (ham → 0, spam → 1)

\- Text vectorization using TF-IDF (Term Frequency–Inverse Document Frequency)

\- Train-test split (80% training, 20% testing)



---



\## 🧠 Machine Learning Model

Algorithm used in this project:



\- Multinomial Naive Bayes (MultinomialNB)



Workflow:

\- Convert text data into numerical vectors using TF-IDF

\- Train the Naive Bayes model on training data

\- Predict results on test data



---



\## 📈 Model Evaluation

The model was evaluated using the following metrics:



\- Accuracy Score

\- Precision

\- Recall

\- F1-score

\- Confusion Matrix



\### ✅ Model Accuracy

Accuracy ≈ 97%





---



This indicates that the model performs very well in detecting spam messages.



---



\## 📊 Visualization

The following visualization was created:



\- Confusion Matrix Heatmap



This helps in understanding the classification performance of the model.



---



\## 💾 Model Saving

The trained model and vectorizer were saved as:



\- spam\_model.pkl

\- vectorizer.pkl



These files can be reused for future predictions without retraining the model.



---



\## ▶ How to Run the Project



Follow the steps below to run the project on your system:



1️⃣ Clone the Repository

```bash

git clone https://github.com/jawwadhameed-lab/spam-ml-project.git



2️⃣ Install Required Libraries

pip install -r requirements.txt



3️⃣ Run the Jupyter Notebook

Open Jupyter Notebook and run the file:

spam\_detection.ipynb



After running the notebook, you will see model training, evaluation results, and predictions.





📂 Project Structure

spam-ml-project/

│

├── sms\_spam.csv          

├── spam\_detection.ipynb    

├── spam\_model.pkl          

├── vectorizer.pkl          

├── README.md               

└── requirements.txt 



🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Jupyter Notebook
* Joblib



👨‍💻 Author



Jawwad Hameed

Machine Learning Student



⭐ Conclusion



This project demonstrates how Machine Learning and NLP can be used to build an intelligent spam detection system with high accuracy.

The Multinomial Naive Bayes model combined with TF-IDF features achieved excellent performance, making this project suitable for real-world applications and academic purposes.



The project can be further enhanced by using advanced NLP models and deep learning techniques.







&nbsp;      











