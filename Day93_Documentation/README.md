# Day 93: Input Validation, Output Encoding & Injection Defenses

## Overview
Reached Day 93 of #120DaysOfCyber by examining why untrusted user input requires server-side validation, how output encoding protects rendering contexts, and how context-aware defenses reduce injection risks, paired with a safe local `curl` check.

## Key Concepts Learned

### 1. Input Validation & Output Encoding
- **Untrusted Input Boundary:** Client-supplied parameters must be validated on the server and handled safely based on where they are used.
- **Validation vs. Encoding:** Input validation checks expected structure/allowlists, while context-aware output encoding ensures special characters are treated as data rather than executable code or markup.

### 2. Injection Prevention & Safe Testing Habits
- **Context Separation:** Pairing output encoding with safe query/data handling (such as parameterized queries) helps prevent untrusted input from altering command or query logic.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and keep real credentials, tokens, private internal IPs, and personal data out of public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day93_Documentation
curl -i -G --data-urlencode "q=test<sample>" "[http://127.0.0.1:8000/search](http://127.0.0.1:8000/search)"
