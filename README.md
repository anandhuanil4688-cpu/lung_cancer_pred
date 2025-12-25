This project is a basic machine learning application developed using Python and Streamlit to predict whether a person is likely to suffer from lung cancer based on lifestyle and environmental factors.
The application takes user inputs such as age, number of cigarettes smoked per day, area air quality, and alcohol consumption, and provides a prediction using a K-Nearest Neighbors (KNN) machine learning model

Objective:
__________

Understand the basics of machine learning classification.
Learn how to deploy ML models using Streamlit.
Create an interactive web application for prediction.

Technologies Used:
_________________

Python
Machine Learning (KNN Algorithm)
Streamlit (for web interface)
Pandas
NumPy
Scikit-learn

Project Structure:
__________________

*── app.py                     # Streamlit web application
*── knn_model.py               # Machine learning model code
*── lung_cancer_model.pkl      # Trained ML model

How the Project Works:
______________________

1.User enters personal and lifestyle details:
   *) Age
   *)Number of cigarettes smoked per day
   *)Area air quality level
   *)Alcohol intake (number of pegs per day)

2.The trained KNN model processes the inputs.

3.The application predicts:
   *)Person will suffer from lung cancer
   *)Person will not suffer from lung cancer
   *)The result is displayed instantly on the web interface.

What i learned from this.
_________________________
   
   1.Gained practical knowledge of machine learning classification
   2.Learned how to build and save ML models
   3.Learned how to deploy ML models using Streamlit
   4.Improved understanding of Python-based project structure

