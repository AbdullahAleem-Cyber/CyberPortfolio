# Day 88: HTTP Headers, Cookies & Input Parameters

## Overview
Continued the web application security track by examining how HTTP headers, cookies, and user input parameters work together in web traffic, paired with a safe local `curl` inspection check.

## Key Concepts Learned

### 1. HTTP Headers & Cookies
- **Request & Response Headers:** Carry metadata such as target host (`Host`), client details (`User-Agent`), and content/control instructions.
- **Cookies & State:** Used to pass state (such as session identifiers) across otherwise stateless HTTP requests, making secure cookie attributes and access controls essential.

### 2. Input Parameters & Safe Testing Habits
- **Client Input Channels:** Parameters arrive via URL query strings (such as `?key=value`) or request bodies and must be treated as untrusted input until validated server-side.
- **Lab & Privacy Discipline:** Practice strictly in authorized environments and keep real credentials, tokens, private internal IPs, and personal data out of public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day88_Documentation
curl -v "[http://127.0.0.1:8000/test?item=demo](http://127.0.0.1:8000/test?item=demo)"
