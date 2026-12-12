# Day 90: Cross-Site Request Forgery (CSRF) & Cookie Defenses

## Overview
Reached Day 90 of #120DaysOfCyber by examining Cross-Site Request Forgery (CSRF), why browsers automatically include cookies on requests, and how anti-CSRF tokens and `SameSite` cookie settings help defend state-changing actions, paired with a safe local `curl` check.

## Key Concepts Learned

### 1. CSRF Mechanics & State-Changing Actions
- **Automatic Cookie Inclusion:** Browsers automatically send applicable cookies with requests to a domain, which can be abused if a site relies solely on cookies to authorize state-changing actions (such as profile or account updates).
- **Trust Boundary Focus:** Distinguishing safe read actions from state-changing actions is key to protecting user intent.

### 2. Defensive Controls & Safe Testing Habits
- **Anti-CSRF Tokens & `SameSite` Cookies:** Server-validated anti-CSRF tokens and appropriate `SameSite` cookie attributes help prevent unauthorized cross-site requests from acting on a user's behalf.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and keep real credentials, real cookies/tokens, private internal IPs, and personal data out of public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day90_Documentation
curl -i -X POST -b "session_demo=test123" -d "action=update_email" "[http://127.0.0.1:8000/settings](http://127.0.0.1:8000/settings)"
