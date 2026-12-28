# Mental Health Disorder Risk Predictor System

## Project Overview
The Mental Health Disorder Risk Predictor is an AI-powered machine learning application developed to evaluate an individual's statistical risk of requiring mental health treatment based on demographic characteristics, workplace environmental factors, and organizational mental health support structures. This system bridges predictive analytics and digital health accessibility.
Moreso, the system applies a trained classification model to generate predictive insights through an interactive web interface, promoting mental health awareness and informed decision-making.

## Live Application & Integration
* **Streamlit Web Application:** [https://mentalhealthpredictor1.streamlit.app/](https://mentalhealthpredictor1.streamlit.app/)
* **Integrated Web Portal:** [https://www.aboveskye.com/health](https://www.aboveskye.com/health) (Navigate via "Mental Health Test Free" and "Take the Test")
* **GitHub Repository:** [https://github.com/Ebenezer-Aliriguzo/mental_health_predictor1](https://github.com/Ebenezer-Aliriguzo/mental_health_predictor1)

## Architecture & Technology Stack
* **Programming Language:** Python 3.9+
* **Web Framework:** Streamlit
* **Machine Learning & Data Processing:** Scikit-Learn, Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Deployment Platform:** Streamlit Community Cloud

## Repository File Structure
```text
mental_health_predictor1/
│
├── mental_health_predictor_app.py  # Main Streamlit application and user interface logic
├── requirements.txt                # Project dependencies and package versions
├── mental_health_predictor.pkl     # Serialized machine learning classification model
├── scaler.pkl                      # Serialized standard feature scaler object
└── README.md                       # Comprehensive project documentation
