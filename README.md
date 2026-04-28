# 🔐 Secure Authentication System with Attack Simulation

## 📌 Overview
This project demonstrates a secure login system built using Flask with modern authentication and security practices. It also includes a brute-force attack simulation script to analyze how security mechanisms prevent unauthorized access.

---

## 🚀 Features

- 🔒 Password hashing using bcrypt  
- ⏱️ Rate limiting (Flask-Limiter)  
- 🚫 Account lockout after multiple failed attempts  
- 📱 Two-Factor Authentication (TOTP) using PyOTP  
- 🔁 Replay attack prevention for OTP  
- 🧪 Brute-force attack simulation using Python requests  

---

## 🛠️ Tech Stack

- Python  
- Flask  
- SQLite  
- bcrypt  
- PyOTP  
- Flask-Limiter  
- Requests  

---

## ⚙️ How It Works

### 🛡️ Secure App (`app.py`)
- Users register with username & password  
- Password is hashed using bcrypt  
- 2FA setup via QR code  
- Login requires password + OTP  
- Rate limiting and lockout prevent brute-force attacks  

### ⚔️ Attack Script (`attack.py`)
- Sends multiple login attempts with different passwords  
- Simulates brute-force attack  
- Observes system responses:
  - FAILED  
  - RATE LIMITED  
  - LOCKED  

---

## 🧪 Steps to Run

```bash
# Run the secure app
python app.py

```
### Open Browser

http://127.0.0.1:5000

```bash
## Run attack script
python attack.py

```
EXIT!
