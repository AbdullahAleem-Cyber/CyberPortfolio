# Day 91: Cross-Origin Resource Sharing (CORS) & Browser Security Headers

## Overview
Reached Day 91 of #120DaysOfCyber by examining how the Same-Origin Policy (SOP), Cross-Origin Resource Sharing (CORS), and key HTTP security headers protect browser interactions, paired with a safe local `curl` check.

## Key Concepts Learned

### 1. Same-Origin Policy & CORS
- **SOP vs. CORS:** SOP restricts unauthorized cross-origin data reads in the browser, while CORS headers (`Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials`) explicitly define permitted cross-origin access.
- **Configuration Risks:** Overly broad CORS policies—especially when paired with credentials—can undermine cross-origin isolation.

### 2. Browser Security Headers & Safe Testing Habits
- **Defensive Headers:** Headers such as `nosniff`, framing protections, and Content Security Policy (CSP) help harden browser behavior against content misinterpretation, framing abuse, and restricted resource loading.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and keep real credentials, tokens, private internal IPs, and personal data out of public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day91_Documentation
curl -i -H "Origin: [http://127.0.0.1:3000](http://127.0.0.1:3000)" "[http://127.0.0.1:8000/api/data](http://127.0.0.1:8000/api/data)"
