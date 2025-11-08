# 🧠 CORD-19 Data Analysis Dashboard

This project explores the **CORD-19 research dataset**, which contains metadata on thousands of COVID-19 research papers. The goal was to perform basic data exploration, visualize insights, and build a simple **Streamlit dashboard** for interactive viewing.

## 🔍 What I Did
- Loaded and explored the `metadata.csv` file from the CORD-19 dataset  
- Cleaned missing or inconsistent data  
- Analyzed key patterns like publication years, top journals, and common keywords  
- Built an interactive Streamlit web app to visualize results  

## 🧰 Tech Stack
- **Python** 🐍  
- **pandas** – for data manipulation  
- **matplotlib / seaborn** – for visualizations  
- **Streamlit** – for the dashboard interface  

## 📊 Dataset
The dataset used is publicly available on Kaggle:  
👉 [CORD-19 Research Challenge – Kaggle](https://www.kaggle.com/datasets/allen-institute-for-ai/CORD-19-research-challenge)  
> Only the `metadata.csv` file (or a smaller sample) was used for this project.

## 🚀 Run It Locally
```bash
streamlit run app.py
