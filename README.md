# SafeLine WAF & DVWA Security Implementation

Internship deliverable for Spinnaker Analytics LLC demonstrating a containerized, rule-based SafeLine Web Application Firewall (WAF) deployed as a reverse proxy on Ubuntu Server 24.04 to inspect HTTP traffic and mitigate OWASP Top 10 attacks against DVWA.

## 1. Objective
Deploy and validate a reverse-proxy Web Application Firewall in front of a deliberately vulnerable web application (DVWA) to block common injection attacks in real time and support OWASP Top 10 compliance.

## 2. Lab Architecture & Environment
- **Host OS:** Ubuntu Server 24.04 (VMware Workstation Pro)
- **WAF Engine:** SafeLine WAF deployed in Docker (acting as an HTTP reverse proxy)
- **Protected Target:** DVWA (Damn Vulnerable Web Application)
- **Traffic Flow:** Client / Test Browser -> SafeLine WAF Reverse Proxy -> DVWA Backend

![SafeLine WAF Dashboard](screenshots/safeline-dashboard.png)

## 3. What I Implemented
- Deployed SafeLine WAF using Docker on Ubuntu Server 24.04.
- Configured SafeLine as a reverse proxy forwarding filtered HTTP traffic to DVWA.
- Enabled real-time traffic inspection and rule-based web attack protection for OWASP Top 10 coverage.

## 4. Attack Testing & Validation
Tested web exploit payloads before and after WAF enforcement:
- **SQL Injection (SQLi):** Blocked in real time (`screenshots/sqli-blocked.png`)
- **Cross-Site Scripting (XSS):** Blocked in real time (`screenshots/xss-blocked.png`)
- **Command Injection:** Blocked in real time (`screenshots/cmdi-blocked.png`)

![Blocked OWASP Attack Log](screenshots/sqli-blocked.png)

## 5. Challenges & Lessons Learned
- [FILL IN: 1–2 real configuration or networking issues you solved, such as Docker port mapping, reverse-proxy upstream routing, or tuning WAF rules]

## 6. Proof of Work
- **LinkedIn Post:** [FILL IN: Paste your LinkedIn post URL]
- **Portfolio:** https://farman868.github.io/
