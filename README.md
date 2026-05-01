# Aurum — AI-Powered Smart Investment Guide


## 🌐 Live Demo

🚀 Access the deployed application here:  
https://aurum-ai-fl5w.onrender.com/

This live version allows users to:
- Optimize portfolios using Modern Portfolio Theory (MPT)
- Analyze risk and expected returns
- Simulate market scenarios
- Get AI-powered financial insights

- 
## Setup Guide & How to Get Your Free Anthropic API Key
Aurum AI is an AI-powered financial planning and investment advisory system designed to simplify complex financial decisions for everyday users.

The platform helps users:
- Plan financial goals with realistic projections
- Optimize portfolios using Modern Portfolio Theory (MPT)
- Rebalance investments based on risk and allocation
- Simulate market crashes to understand downside risk
- Calculate SIP growth using compounding
- Get personalized investment suggestions using AI

Unlike traditional tools, Aurum AI combines mathematical optimization with AI-driven explanations, making financial decision-making both data-driven and easy to understand.
---
## 🚀 Features

- Goal-based investment planning
- Portfolio optimization using MPT
- Risk simulation (market crash analysis)
- SIP growth calculator
- AI-powered financial suggestions
- Portfolio rebalancing system

 ## 📂 Project Structure

aurum-ai/
│── app.py  
│── templates/  
│── static/  
│── requirements.txt  
│── README.md  

## 🔑 STEP 1 — Get Your Free Anthropic API Key

1. Go to: https://console.anthropic.com/
2. Click **"Sign Up"** (free — no credit card required for the free tier)
3. Verify your email and log in
4. In the left sidebar, click **"API Keys"**
5. Click **"+ Create Key"**
6. Give it a name like `aurum-app`
7. **Copy the key** — it looks like: `sk-ant-api03-xxxxxxxxxx...`
   ⚠️ You only see it once! Save it somewhere safe.

---

## 💻 STEP 2 — Set the API Key in Your Code

### Option A — Environment Variable (RECOMMENDED, most secure)

**Windows (Command Prompt):**
```
set ANTHROPIC_API_KEY=sk-ant-YOUR_KEY_HERE
python app.py
```

**Windows (PowerShell):**
```
$env:ANTHROPIC_API_KEY="sk-ant-YOUR_KEY_HERE"
python app.py
```

**Mac / Linux:**
```
export ANTHROPIC_API_KEY="sk-ant-YOUR_KEY_HERE"
python app.py
```

### Option B — Paste directly in app.py (simple but less secure)

Open `app.py` and find line:
```python
ANTHROPIC_API_KEY = os.environ.get("ANTHROPIC_API_KEY", "YOUR_ANTHROPIC_API_KEY_HERE")
```

Replace `"YOUR_ANTHROPIC_API_KEY_HERE"` with your actual key:
```python
ANTHROPIC_API_KEY = os.environ.get("ANTHROPIC_API_KEY", "sk-ant-api03-YOUR_REAL_KEY")
```

---

## 📦 STEP 3 — Install Dependencies

```bash
pip install flask anthropic
```

Or using the requirements file:
```bash
pip install -r requirements.txt
```

---

## 🚀 STEP 4 — Run the App

```bash
python app.py
```

Open your browser at: **http://localhost:5000**

---

## 📁 Project Structure

```
aurum-ai/
├── app.py              ← Main Flask app (AI + auth + all APIs)
├── requirements.txt    ← Python dependencies
├── users.json          ← User database (auto-created on first signup)
├── README.md           ← This file
├── templates/
│   ├── index.html      ← Main dashboard (all tools + AI chat)
│   └── login.html      ← Login / Register page
└── static/
    └── style.css       ← Optional extra styles
```

---

## 🤖 How the AI Works

The app uses **Claude claude-opus-4-5** (Anthropic's most capable model) for:

| Feature | What Claude does |
|---|---|
| **AI Chat** | Full conversation with memory, personalised to your profile |
| **Goal Planner** | Analyses your SIP gap and gives India-specific advice |
| **Health Score** | Explains your score weaknesses with actionable fixes |
| **Rebalancer** | Explains tax implications (LTCG/STCG) of rebalancing |
| **Crash Simulator** | Calm, evidence-based advice during market crashes |
| **Suggestions** | Generates personalised instrument list as structured JSON |

---

## 👤 User Login System

- Users register with name, email, password
- Passwords are hashed with SHA-256 (never stored in plain text)
- Session persisted with Flask cookies
- User profile saved: risk preference, income, expenses, investment goal
- Last 20 AI chat messages saved per user
- Users can continue as guests (limited personalisation)

---

## 🔧 Customisation

**Change the AI model:**
In `app.py`, find `model="claude-opus-4-5"` and change to:
- `claude-opus-4-5` — most capable (default)
- `claude-haiku-4-5-20251001` — fastest and cheapest

**Use a real database:**
Replace `users.json` with SQLite or PostgreSQL for production.

**Secret key:**
Set `SECRET_KEY` environment variable for secure sessions:
```
export SECRET_KEY="your-long-random-string-here"
```

---

## 📋 API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `GET /` | GET | Main dashboard |
| `GET /login` | GET | Login / Register page |
| `POST /api/auth/register` | POST | Create account |
| `POST /api/auth/login` | POST | Sign in |
| `POST /api/auth/logout` | POST | Sign out |
| `GET /api/auth/me` | GET | Get current user |
| `POST /api/ai-chat` | POST | AI conversation |
| `POST /api/goal-planner` | POST | Goal analysis |
| `POST /api/health-score` | POST | Financial health |
| `POST /api/rebalance` | POST | Portfolio rebalancing |
| `POST /api/crash-simulator` | POST | Crash stress test |
| `POST /api/sip` | POST | SIP calculator |
| `POST /api/suggestions` | POST | AI instrument suggestions |

---

*Disclaimer: This app is for educational purposes only. Not SEBI-registered investment advice.*
