# 🌊 LLM Water Footprint Analysis  
### *A Data Analysis & Machine Learning Project*

----

## 📌 Overview
Large Language Models (LLMs) require huge amounts of computing power, which leads to high **water consumption** in data centers due to cooling.  

This project analyzes:
- Water usage of different AI models  
- Comparison between cloud providers  
- Factors affecting water consumption  
- Prediction of water usage using Machine Learning  

This study helps create awareness about the **environmental impact of AI** and supports sustainable AI development.

---

## 🎯 Aim
To analyze and predict the water consumption of LLMs using data visualization and a simple machine learning model.

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-Learn  
- Google Colab  

---

## 📁 Dataset Description
- 70 rows  
- 23 columns  
- Contains:
  - Model details  
  - Cloud provider  
  - Region  
  - Training & inference metrics  
  - Water consumption metrics  

Dataset is complete with **0 missing values**.

---

## 🔍 What This Project Includes
### ✔ 1. Data Cleaning  
### ✔ 2. Exploratory Data Analysis (EDA)  
- Water usage by model  
- Cloud provider comparison  
- Heatmap (model × provider)  
- Histogram of total water usage  
- Scatter plot (GPU hours vs water usage)

### ✔ 3. Machine Learning Model  
A **Linear Regression** model predicts `Total_Water_Liters` based on:
- Training hours  
- GPU compute hours  
- Inference time  
- Token usage  
- Instance usage hours  

---

## 📊 Visualizations
(Images are stored in the `images/` folder)
![Model Water Usage](images/model_water_plot.png)
![Cloud Provider Usage](images/provider_usage_plot.png)
![Heatmap](images/heatmap.png)
![Histogram](images/histogram.png)
![Scatter Plot](images/scatter.png)


---

## 🔎 Key Observations
1. Falcon model has the highest water consumption.  
2. LLaMA-2 and BERT models are more water-efficient.  
3. AWS shows the highest water footprint among cloud providers.  
4. Azure is the most water-efficient provider in this dataset.  
5. GPU Compute Hours has the highest impact on water usage.  
6. Most models fall in the 1500–3000 liters water usage range.  
7. Water usage increases with GPU hours (scatter plot trend).  

---

## 🏁 Conclusion
This project shows the significant environmental impact of AI through water consumption analysis.  
The ML model provides a simple way to estimate water usage for future AI workloads.  
The findings highlight the need for **greener, more sustainable AI development**.

---

## 🚀 Future Scope
- Add more ML models for better prediction accuracy  
- Use real cloud water consumption APIs  
- Build a Streamlit dashboard  
- Compare energy vs water footprint together  

---
