# 📰 AI Fake News Detection & News Aggregator System

An **AI-powered web application** that automatically aggregates news from online sources and evaluates their credibility using **state-of-the-art NLP and Transformer-based models**. The system classifies news articles as **Real or Fake**, provides **confidence and credibility scores**, and allows **model comparison through an admin dashboard**.

This project unifies **news aggregation**, **fake news detection**, and **model benchmarking** into a single, easy-to-use platform.

---

## 🎯 Objectives

- Detect fake news using **Natural Language Processing (NLP)** and **Deep Learning**
- Assign **confidence scores** and **credibility labels**
- Aggregate news articles from URLs and raw text
- Compare predictions from **multiple AI models** (Admin view)
- Provide a **secure, user-friendly Flask-based web interface**

---

## 🚀 Key Features

- 🔍 **Fake News Classification** (Real / Fake)
- 📊 **Confidence Score & Credibility Label**
- 🌐 **News Aggregation from URLs**
- 🤖 **Transformer-based Models (BERT & RoBERTa)**
- 👤 **User Dashboard** (Hugging Face Model)
- 🛠️ **Admin Dashboard** (Model Comparison)
- ⚡ **Optimized Inference for Fast Predictions**
- 🔐 **Secure Admin Authentication**

---

## 🧠 Technologies Used

### Programming & Frameworks
- Python
- Flask
- HTML, CSS, JavaScript

### Machine Learning & NLP
- BERT (Locally Trained Model)
- RoBERTa (Hugging Face Pre-trained Model)
- Hugging Face Transformers
- NLTK

### Libraries & Tools
- Pandas, NumPy
- PyTorch
- BeautifulSoup
- Newspaper3k
- Requests
- MongoDB (optional, for user/admin data)

---

## 🏗️ System Architecture

1. User submits a **news URL or raw text**
2. News content is **scraped and cleaned**
3. Text **preprocessing & tokenization**
4. Prediction using **AI models**
5. **Confidence & credibility score** calculation
6. Results displayed on the **dashboard**

---

## 📂 Project Structure

```text
AI-Fake-News-Detection/
│
├── app.py
├── model_utils.py
├── config.py
├── requirements.txt
├── README.md
│
├── data/
│   ├── Fake.csv
│   └── True.csv
│
├── models/
│   ├── bert_model/
│   └── tokenizer/
│
├── templates/
│   ├── index.html
│   ├── user_dashboard.html
│   ├── admin_dashboard.html
│   └── login.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
