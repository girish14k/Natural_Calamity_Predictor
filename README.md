# Natural_Calamity_Predictor

# **Natural Calamity Predictor 🌍**

The **Natural Calamity Predictor** is a web application that estimates the likelihood of a natural disaster occurring in a specific area. The prediction is based on historical disaster data and several environmental parameters provided by the user.

This project was created as a fun learning experiment during my **Master’s first semester (Jan 2024)** to explore data-driven prediction models and web application development.

---

## **🔍 Project Overview**

The application takes in real-world environmental inputs and uses a trained model (built on previous natural disaster datasets) to predict whether a natural calamity is likely to occur in that region.

The goal of this project is **educational**, helping understand how machine learning models can be applied to environmental risk assessment.

---

## **📌 Input Parameters**

The prediction model uses the following features:

- **Latitude**
- **Longitude**
- **Temperature (°C)**
- **Humidity (%)**
- **Atmospheric Pressure (hPa)**
- **Wind Speed (km/h)**
- **Precipitation (mm)**
- **Seismic Activity (Richter scale)**

These values are fed into the model, which then outputs a prediction based on historical patterns.

---
## **🧠 How It Works**
1. A dataset of previous natural disasters is preprocessed and used to train a machine learning model.  
2. The web application collects environmental data from the user.  
3. The trained model analyzes the inputs and predicts whether a natural calamity is likely.  
4. The result is displayed on the web interface.

---
## **💻 Tech Stack**
- Frontend: HTML, CSS, JavaScript  
- Backend: Python (Flask)  
- Machine Learning: Scikit-learn / Pandas / NumPy  
- Dataset: Historical natural disaster records  
---
## **🚀 How to Run the Project**
1. Clone the repository  
2. Install required dependencies  
3. Run the backend server  
4. Open the web app in your browser  
5. Enter the environmental parameters and view the prediction  
---
## **📚 Purpose**
This project is not intended for real-world disaster forecasting.  
It is a learning project built to deepen my knowledge on:
- Data preprocessing  
- Machine learning model training  
- Web application integration  
- Environmental data interpretation  

---
**📅 Created**
January 2024  
Master’s Program – Semester 1  
