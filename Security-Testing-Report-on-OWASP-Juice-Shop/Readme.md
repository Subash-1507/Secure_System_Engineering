# 🔐 Secure System Engineering Lab – OWASP Juice Shop Security Testing

## 📌 Project Overview

This project focuses on **web application security testing** using the **OWASP Juice Shop** platform. It demonstrates the identification, exploitation, and analysis of common vulnerabilities aligned with **OWASP Top 10 security risks**.

The objective is to understand how insecure implementations can lead to **data breaches, authentication bypass, and privilege escalation**, while also evaluating secure mechanisms like **access control, JWT validation, and multi-factor authentication (MFA)**.

---

## 🚀 Key Skills & Technologies

* Web Application Security Testing
* OWASP Top 10 Vulnerabilities
* Penetration Testing (Manual)
* JWT (JSON Web Token) Analysis
* DevTools & HTTP Request Manipulation
* Authentication & Authorization Testing
* Secure Coding Practices
* Cybersecurity Risk Assessment

---

## 🛠️ Tools & Environment

* OWASP Juice Shop (Vulnerable Web Application)
* Browser DevTools (Chrome/Firefox)
* JWT Decoder (jwt.io)
* Localhost Testing Environment

---

## 🔍 Vulnerabilities Tested

### 1. Session Hijacking (Cookie Theft)

* Extracted JWT token from browser storage
* Reused token in another session to bypass login
* Result: Unauthorized access without credentials
  📌 Demonstrates weak session management 

---

### 2. Insecure Direct Object Reference (IDOR)

* Manipulated API endpoint (`/rest/basket/{id}`)
* Accessed other users' data without authorization
* Result: Sensitive data exposure
  📌 Highlights lack of proper authorization checks 

---

### 3. Missing Access Control (Tested Secure Case)

* Attempted access to admin panel without privileges
* Result: Access denied (403 Forbidden)
  ✅ Proper access control implemented 

---

### 4. Two-Factor Authentication (2FA) Bypass Attempt

* Intercepted and modified OTP verification request
* Tested invalid OTP values
* Result: Request rejected (401 Unauthorized)
  ✅ Strong OTP validation prevents bypass 

---

### 5. Cross-Site Request Forgery (CSRF)

* Created malicious HTML form to trigger request
* Result: Attack failed due to missing JWT token
  📌 JWT-based authentication mitigates CSRF 

---

### 6. Cross-Site Scripting (XSS)

* Injected malicious script into application input
* Result: Script execution in browser (popup)
  📌 Indicates improper input validation 

---

### 7. SQL Injection (Authentication Bypass)

* Injected malicious SQL payload in login fields
* Result: Logged in as admin user
  📌 Demonstrates lack of input sanitization 

---

### 8. JWT Token Tampering (Tested Secure Case)

* Decoded JWT and analyzed role-based access
* Result: Admin access restricted properly
  ✅ Secure token validation enforced 

---

### 9. Password Reset Vulnerability

* Password reset based only on security questions
* No OTP/email verification
* Unlimited attempts allowed
  📌 Weak authentication mechanism 

---

## 🔐 Security Best Practices Identified

* Use **strong passwords** (12+ characters, mixed types)
* Implement **password hashing (bcrypt)**
* Enable **Multi-Factor Authentication (MFA)**
* Apply **rate limiting** to prevent brute force attacks
* Avoid storing credentials in plain text

---

## 📊 Key Takeaways

* Poor input validation leads to **SQL Injection & XSS attacks**
* Weak authentication enables **account takeover**
* Missing authorization checks cause **data exposure (IDOR)**
* Strong implementations like **JWT validation and 2FA** significantly improve security

---

## 📁 Repository

🔗 GitHub: [https://github.com/Subash-1507/Secure_System_Engineering.git](https://github.com/Subash-1507/Secure_System_Engineering.git)

---

## 👤 Author

**Subash Chandra Bose**
Secure System Engineering Lab

---

## 📌 Conclusion

This project demonstrates real-world exploitation of critical web vulnerabilities and emphasizes the importance of **secure coding, authentication mechanisms, and proper access control**. It bridges the gap between **theoretical cybersecurity concepts and practical penetration testing skills**, making it highly relevant for roles in **Cybersecurity, Application Security, and Ethical Hacking**.

