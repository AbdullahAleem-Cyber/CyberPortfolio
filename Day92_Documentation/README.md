# Day 92: Session Security, Cookie Attributes & Token Hygiene

## Overview
Reached Day 92 of #120DaysOfCyber by examining session lifecycle hygiene, key cookie security attributes (`HttpOnly`, `Secure`, `SameSite`), and safe token handling practices, paired with a safe local `curl` check.

## Key Concepts Learned

### 1. Cookie Attributes & Browser Protections
- **`HttpOnly` & `Secure`:** Help restrict script access to session cookies and enforce encrypted transport over HTTPS.
- **`SameSite` & Session Lifecycle:** Pairing thoughtful cross-site cookie rules with strong random token generation, session rotation, and expiration reduces hijacking and replay risks.

### 2. Token Hygiene & Safe Testing Habits
- **Predictability & Exposure:** Avoid weak/guessable tokens and never expose real session values, credentials, or sensitive identifiers in logs or public repositories.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and keep real credentials, tokens, private internal IPs, and personal data out of public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day92_Documentation
curl -v -b "demo_sid=sample_session_id" "[http://127.0.0.1:8000/session/status](http://127.0.0.1:8000/session/status)"
