🌱 Smart Irrigation UI

A Machine Learning-based Smart Irrigation System with an interactive user interface that predicts whether irrigation is needed based on weather and soil conditions.
The project is built in a Jupyter Notebook with sliders + prediction button for user-friendly interaction.

🚀 Features

📊 Dataset Preview – Simple synthetic dataset for demo

✅ Model Training – Random Forest Classifier with evaluation metrics

📈 Feature Importance Visualization – Key factors affecting irrigation

🎛️ Interactive User Interface – Sliders for Temperature, Humidity, Soil Moisture & Rainfall

🌾 Real-time Prediction – Outputs Irrigation Needed ✅ or Not Needed ❌

🛠️ Tech Stack

Python 3.x

Jupyter Notebook

Scikit-learn (ML model)

Matplotlib & Seaborn (visualizations)

ipywidgets (interactive UI)

📂 File Structure
📁 smart-irrigation-ui
 ┣ 📄 smart_irrigation_presentation.ipynb   # Final polished notebook
 ┣ 📄 requirements.txt                      # Dependencies
 ┣ 📄 README.md                             # Project documentation

⚡ How to Run
🔹 Option 1: Run Locally
git clone https://github.com/neerudiarunkumar4/smart-irrigation-ui.git
cd smart-irrigation-ui
pip install -r requirements.txt
jupyter notebook smart_irrigation_presentation.ipynb

🌾 Demo

Example Input: Temp=29, Humidity=50, SoilMoisture=22, Rainfall=5

Output: ✅ Irrigation Needed!

📌 Future Improvements

Connect with real IoT sensors for live soil & weather data

Deploy as a Flask/Django web app

Add crop-specific irrigation models
