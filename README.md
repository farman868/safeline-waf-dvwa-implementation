# SafeLine WAF & DVWA Security Implementation

A containerized **SafeLine Web Application Firewall (WAF) Community Edition v9.4.3** deployed on **Ubuntu 24.04 LTS** as an HTTP/HTTPS reverse proxy protecting **DVWA (Damn Vulnerable Web Application)** against **OWASP Top 10** attacks, CSRF, SSRF, and HTTP flood traffic.

- **Portfolio Case Study:** https://farman868.github.io/
- **Proof of Work (LinkedIn):** https://www.linkedin.com/feed/update/urn:li:activity:7522007398593482752/

---

## Architecture Overview

```text
[ Client / Attacker (Kali Linux - 192.168.1.7) ]
              |
              | HTTP (80) / HTTPS (443)
              v
+-----------------------------------------------------+
| SafeLine WAF (Docker - 192.168.1.101)               |
|  - Ports: 80 (HTTP), 443 (HTTPS), 9443 (Admin UI)   |
|  - Containers: safeline-tengine & safeline-mgt      |
|  - Semantic Engine: SQLi, XSS, SSRF, CSRF, Flood    |
+-----------------------------------------------------+
              |
              | Clean Proxied Traffic (HTTP Port 8080)
              v
+-----------------------------------------------------+
| Apache2 Web Server (127.0.0.1:8080)                 |
|  - Isolated from direct external access             |
|  - Hosts DVWA (PHP Application)                     |
+-----------------------------------------------------+
              |
              v
+-----------------------------------------------------+
| MySQL Database ('dvwa'@'localhost')                 |
+-----------------------------------------------------+
```

---

## Environment Summary

| Component | Details |
| :--- | :--- |
| **Host System** | Windows 11 (Intel Core i7-12700H, NVIDIA RTX 4060) |
| **Hypervisor** | VMware Workstation Pro |
| **Guest OS** | Ubuntu 24.04 LTS (`192.168.1.101`) |
| **WAF Software** | SafeLine WAF Community Edition `v9.4.3` (Docker: `safeline-tengine`, `safeline-mgt`) |
| **Backend Server** | Apache2 (shifted from port `80` to `8080` to prevent bypass) |
| **Target App** | Damn Vulnerable Web Application (DVWA - PHP/MySQL) |
| **Attacker Node** | Kali Linux (`192.168.1.7`) |
| **Management Console** | HTTPS on isolated port `https://192.168.1.101:9443` |

---

## Security Rule Configuration

- **Semantic Analysis (Balance Mode):** Enabled globally for **SQL Injection**, **XSS**, **File Uploading**, **File Including**, **CMD Injection**, **Java/PHP Code Injection**, **Java/PHP Unserialize**, **ASP Code Injection**, **SSTI**, **CSRF**, **SSRF**, and **Malicious HTTP**.
- **Custom Access Control (`Allow & Deny`):** Manual deny rule (`block kali`) blocking threat IP `192.168.1.7` from accessing `/DVWA/login.php`.
- **HTTP Flood / Rate Limiting:**
  - *Initial Validation:* `3 requests / 10 seconds` → **1-minute block** (verified rapid-refresh detection).
  - *Tuned Production Threshold:* `30 requests / 10 seconds` → **60-minute block** (reduces false positives while stopping automated floods).

---

## Attack Testing & Mitigation Summary

| Attack Type | Test Payload / Vector | Expected Result (No WAF) | Actual Result (With SafeLine WAF) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **SQL Injection (SQLi)** | `?id=-1' OR '1'='1` | Unauthorized SQL query exposes user records | Intercepted by semantic engine; returned `403 Access Forbidden` | Mitigated |
| **Cross-Site Scripting (XSS)** | `?name=<script>alert(1)</script>` | Arbitrary JavaScript executes in browser | Detected `<script>` tag; connection dropped | Mitigated |
| **Server-Side Request Forgery (SSRF)** | `?page=http://169.254.169.254/latest/meta-data/` | Server attempts to fetch internal metadata | Internal routing attempt blocked; returned `403 Access Forbidden` | Mitigated |
| **CSRF (Hybrid XSS)** | `?password_new=<script>alert('CSRF')</script>` | State-changing password request executed | Hybrid payload detected and neutralized | Mitigated |
| **HTTP Flood (DoS)** | `ab -n 1000 -c 50` | CPU/RAM spikes or service degradation | Rate limiting triggered (`30 req/10s`); attacker IP blocked for 60 min | Mitigated |

---

## Performance Benchmarks (ApacheBench)

Stress-tested from Kali Linux (`192.168.1.7`) with **1,000 requests** and **50 concurrent connections** (`ab -n 1000 -c 50`):

| Target | Mean Response Time | Throughput | Failed Requests |
| :--- | :--- | :--- | :--- |
| **Direct Apache Backend (Port 8080)** | `19.439 ms` | `2,572.19 req/sec` | `0` |
| **SafeLine WAF Proxy (Port 80)** | `347.613 ms` | `143.84 req/sec` | `0` |

*Key takeaway:* The containerized semantic engine introduced expected inspection latency under heavy concurrent load while maintaining a **100% completion rate with zero failed requests**.

---

## Compliance & Hardening Notes

- **OWASP Top 10 Alignment:** Mitigates **A01:2021** (Broken Access Control / CSRF), **A03:2021** (SQLi, Command Injection, XSS), and **A10:2021** (SSRF).
- **PCI DSS (Req. 6.6 / 6.4.2):** Demonstrates automated, real-time web attack protection and centralized event logging (note: formal certification requires an external audit).
- **RBAC & Credential Hardening:** SafeLine Community Edition limits multi-user RBAC to paid tiers. Compensating controls include isolating the admin console to HTTPS port `9443` and resetting the master admin credential directly from the host terminal (`sudo docker exec safeline-mgt resetadmin`).

---

## Deployment Quick-Start

1. **Shift Apache2 to Port `8080`:** Edit `/etc/apache2/ports.conf` from `Listen 80` to `Listen 8080` so external traffic cannot bypass the WAF.
2. **Install SafeLine WAF (Docker):**
   ```bash
   bash -c "$(curl -fsSLk [https://waf.chaitin.com/release/latest/setup.sh](https://waf.chaitin.com/release/latest/setup.sh))"
   ```
3. **Configure SSL/TLS:** Upload a full PEM `.crt` and `.key` pair (including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` headers) under **Settings → SSL Cert → Add Cert**.
4. **Add Upstream Application:** Create an application listening on ports `80` / `443`, point the upstream URL to `http://127.0.0.1:8080`, and toggle **Web Attack Protection** to **ON**.

---

## Screenshots

Evidence screenshots are stored in the [`screenshots/`](./screenshots) folder.

<!-- Uncomment and replace with your actual filenames inside screenshots/
![SafeLine Statistics Dashboard](screenshots/statistics.png)
![SQLi & SSRF Blocked Events](screenshots/attacks-log.png)
![Access Forbidden Block Page](screenshots/block-page.png)
![ApacheBench Comparison](screenshots/apachebench.png)
-->

---

## Author

**Mohammed Farman** · SOC Analyst  
[Portfolio](https://farman868.github.io/) · [GitHub](https://github.com/farman868) · [LinkedIn](https://www.linkedin.com/in/mohammed-farman-a314542a4/)
````[cite: 9, 10, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]

### Quick Checklist After Pasting
1. Open **`README.md.txt`** → click the **pencil icon** → rename it to **`README.md`**.
2. Replace its contents with the Markdown above and click **Commit changes**.
3. Check the **Preview** tab first to confirm the tables and ASCII diagram render cleanly.
