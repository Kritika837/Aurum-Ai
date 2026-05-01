# 💰 Aurum AI — Smart Investment Diversification Guide

Aurum AI is a full-stack AI-powered financial planning system that helps users make smarter investment decisions using data, mathematics, and AI.

---

## 🌐 Live Demo

🚀 Access the deployed application:
https://aurum-ai-fl5w.onrender.com/

---

## 🎯 Problem Statement

Most people want to invest but lack:

* personalized guidance
* understanding of risk
* access to affordable financial advisors

Aurum AI solves this by combining:

* Modern Portfolio Theory (MPT)
* Real market data
* AI-driven explanations

---

## 🚀 Features

* 📊 Portfolio Optimization (MPT) — optimal risk-return allocation
* 📉 Risk Simulation — market crash analysis
* 💰 SIP Calculator — future investment projections
* 🎯 Goal Planner — personalized financial planning
* 🔄 Portfolio Rebalancer — smart asset redistribution
* 🤖 AI Suggestions — easy-to-understand financial advice

---

## 🧠 How It Works

1. User enters financial data
2. Frontend sends data via API
3. Backend processes using:

   * NumPy & Pandas (financial calculations)
   * MPT optimization
4. Yahoo Finance provides real market data
5. AI (Gemini) converts results into simple explanations
6. Results are visualized using charts

---

## 🛠️ Tech Stack

| Layer           | Technology            |
| --------------- | --------------------- |
| Frontend        | HTML, CSS, JavaScript |
| Backend         | Python (Flask)        |
| Data Processing | NumPy, Pandas         |
| Financial Data  | Yahoo Finance API     |
| AI Integration  | Gemini API            |
| Visualization   | Chart.js              |
| Deployment      | Render                |
| Version Control | Git, GitHub           |

---

## 📂 Project Structure

aurum-ai/
├── app.py
├── requirements.txt
├── README.md
├── templates/
│   ├── index.html
│   └── login.html
├── static/
│   └── style.css

---

## ⚙️ Setup & Run Locally

### 1. Clone the repository

git clone https://github.com/your-username/aurum-ai.git
cd aurum-ai

### 2. Install dependencies

pip install -r requirements.txt

### 3. Create `.env` file

GEMINI_API_KEY=your_api_key_here

### 4. Run the application

python app.py

Open: http://localhost:5000

---

## 🔐 Environment Variables

| Variable       | Description              |
| -------------- | ------------------------ |
| GEMINI_API_KEY | Required for AI features |

---

## 📡 API Endpoints

| Endpoint         | Description            |
| ---------------- | ---------------------- |
| /api/mpt         | Portfolio optimization |
| /api/sip         | SIP calculation        |
| /api/rebalance   | Portfolio rebalancing  |
| /api/crash       | Risk simulation        |
| /api/suggestions | AI investment advice   |

---

## ⚠️ Limitations

* Uses historical data (not future prediction)
* Simplified financial model
* No real-time brokerage integration

---

## 🔮 Future Improvements

* Real-time portfolio tracking
* Database integration
* Advanced ML-based predictions
* Improved authentication system

---

## 📌 Key Highlight

“We separate computation (math) from interpretation (AI) to ensure both accuracy and usability.”

---

## ⚠️ Disclaimer

This project is for educational purposes only.
It does not provide financial or investment advice.

---

## 👩‍💻 Author

Kritika Singh
