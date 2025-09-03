# 🛡️ AI-Agent Powered Cybersecurity Framework for FinTech

## 📌 Overview
This project builds a **multi-agent AI cybersecurity framework** to detect and mitigate threats in **fintech applications**.  
By combining **AI agents** with **machine learning models**, the system detects fraud, phishing, account takeover, and insider threats in real-time.  

The novelty of this project lies in using **AI agents with specialized roles** that **collaborate** to secure financial systems.

---

## 🎯 Features
- 🤖 **Multi-Agent Collaboration** using frameworks like **LangChain / AutoGen / CrewAI**.
- 💳 **Fraud Detection Agent**: Detects suspicious financial transactions.
- 📩 **Phishing Detection Agent**: Detects phishing emails/SMS/app messages.
- 👤 **Behavioral Biometrics Agent**: Monitors user activity (keystrokes, device fingerprints).
- 🕵️ **Adversary Simulation Agent**: Generates synthetic phishing/fraud attempts for testing.
- ⚡ **Response Agent**: Takes automated actions (block, 2FA, alert admin).
- 📊 **Dashboard & Visualization** for agent collaboration and decision-making.

---

## 🏗️ Architecture
      ┌───────────────────┐
      │ Transaction Agent │─────┐
      └───────────────────┘     │
      ┌───────────────────┐     │
      │ Phishing Agent    │─────┼──►  Multi-Agent Coordinator (CrewAI / LangChain)
      └───────────────────┘     │
      ┌───────────────────┐     │
      │ Biometrics Agent  │─────┘
      └───────────────────┘
                │
      ┌───────────────────┐
      │ Response Agent    │ → Block / Alert / MFA
      └───────────────────┘
                │
      ┌───────────────────┐
      │ Visualization UI  │
      └───────────────────┘

---

## 📂 Project Structure
fintech-cybersecurity-ai/
│── agents/
│ ├── fraud_agent.py
│ ├── phishing_agent.py
│ ├── biometrics_agent.py
│ ├── adversary_agent.py
│ └── response_agent.py
│
│── data/
│ ├── transactions/ # IEEE-CIS Fraud Dataset / PaySim
│ ├── phishing/ # PhishTank / Email datasets
│ └── biometrics/ # Keystroke / synthetic datasets
│
│── models/
│ ├── fraud_model.pkl
│ ├── phishing_model.pkl
│ └── biometrics_model.pkl
│
│── notebooks/
│ ├── fraud_training.ipynb
│ ├── phishing_training.ipynb
│ └── biometrics_training.ipynb
│
│── dashboard/
│ └── app.py # Streamlit / Flask dashboard
│
│── requirements.txt
│── README.md
│── main.py # Entry point to run all agents


---

## 📊 Datasets
- **Fraud Detection**  
  - [IEEE-CIS Fraud Detection (Kaggle)](https://www.kaggle.com/c/ieee-fraud-detection)  
  - [PaySim1 (Mobile Money Simulation)](https://www.kaggle.com/ntnu-testimon/paysim1)  

- **Phishing Detection**  
  - [PhishTank URLs](https://phishtank.org/)  
  - [SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection)  

- **Behavioral Biometrics**  
  - [Keystroke Dynamics Dataset](https://www.cs.cmu.edu/~keystroke/)  
  - Optionally, collect **synthetic biometrics** during testing.  

---
