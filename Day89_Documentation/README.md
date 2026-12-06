# Day 89: Authentication vs. Authorization & Access Control Basics

## Overview
Continued the web application security track by distinguishing authentication from authorization, reviewing why missing authorization checks create risk, and running a safe local `curl` header check.

## Key Concepts Learned

### 1. Authentication vs. Authorization
- **Authentication:** Verifies a user's identity (proving who they are) before establishing a session or granting access.
- **Authorization:** Determines what actions or resources an authenticated user is permitted to access, enforcing boundaries such as object ownership and role permissions.

### 2. Access Control Risk & Safe Testing Habits
- **Missing Authorization Checks:** Being logged in does not automatically grant permission for every endpoint, object, or administrative action.
- **Lab & Privacy Discipline:** Practice strictly in authorized labs and exclude real credentials, session tokens, private internal IPs, or personal data from public documentation.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day89_Documentation
curl -i -H "X-Auth-Check: demo" "[http://127.0.0.1:8000/account](http://127.0.0.1:8000/account)"
