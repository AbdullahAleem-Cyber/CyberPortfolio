# Day 87: Web Application Security Fundamentals & HTTP Anatomy

## Overview
Started the web application security track by exploring how HTTP requests and responses work, how sessions and cookies track user state across requests, and how to pair conceptual learning with a safe local header check.

## Key Concepts Learned

### 1. HTTP Requests, Responses & Status Codes
- **Requests & Methods:** Clients send structured requests (such as `GET`, `POST`, and `HEAD`) with headers and parameters to request or submit data on a web server.
- **Responses & Status Codes:** Servers return status codes and content showing how a request was handled (such as `200` OK, `302` redirect, `403` forbidden, or `404` not found).

### 2. Sessions, Cookies & Safe Testing Habits
- **Sessions & Cookies:** Session identifiers and cookies maintain user state across separate HTTP requests, making strong session protection and access controls critical.
- **Safe Lab & Privacy Discipline:** Only test authorized targets, and keep real passwords, session cookies/tokens, private internal IP addresses, and personal data out of public notes.

## Practical Check Run (Safe Local Loopback)
```bash
cd ~/CyberPortfolio/Day87_Documentation
curl -I [http://127.0.0.1](http://127.0.0.1)
