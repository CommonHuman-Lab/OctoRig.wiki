All labs run as named Docker containers with the `octorig-` prefix. Each is self-contained — start and stop independently.

> **Warning:** All labs contain intentionally vulnerable software. Run in an isolated environment. Do not expose on a public network.

---

## Available Labs

| ID | Name | Description | IP |
| -- | ---- | ----------- | -- |
| 1 | [**Rewind**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/rewindrange/README.md) | Retro gaming and media storefront featuring SQL injection, XSS, IDOR, and insecure legacy functionality | `172.28.1.2` |
| 2 | [**TradeFloor**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/tradefloor/README.md) | Vulnerable trading platform with XXE, CSRF, mass assignment, SQLi, IDOR, and stored XSS | `172.28.2.2` |
| 3 | [**GoldenAce**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/goldenace/README.md) | Online casino environment containing SQLi, JWT flaws, IDOR, stored XSS, CSRF, and business logic vulnerabilities | `172.28.3.2` |
| 4 | [**HumanBank**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/humanbank/README.md) | Vulnerable online banking application with authentication flaws, SQLi, XSS, insecure uploads, and business logic abuse | `172.28.4.2` |
| 5 | [**MediHuman**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/medihuman/README.md) | Healthcare patient portal exposing SQLi, IDOR, XSS, insecure file handling, and weak SSH/FTP configurations | `172.28.5.2` |
| 6 | [**NetPulse**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/netpulse/README.md) | 90s-inspired ISP management portal vulnerable to SSRF, SSTI, command injection, open redirects, SQLi, IDOR, and XSS | `172.28.6.2` |
| 7 | [**Limelight**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/limelight/README.md) | Vulnerable cinema booking platform with SQLi, XSS, IDOR, SSTI, CSRF, business logic abuse, and mass assignment | `172.28.7.2` |
| 8 | [**SubVerse**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/subverse/README.md) | Reddit-like community forum with SQLi, XSS, IDOR, CSRF, SSTI, command injection, mass assignment, and file upload | `172.28.18.2` |
| 9 | [**BreachSQL**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/firerange/README.md) | Tiered SQL injection challenges (T1-T5) for SQLi practice | `172.28.8.2` |
| 10 | [**StingXSS**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/stingxss/README.md) | Tiered XSS challenges (T1-T8) for XSS injection practice | `172.28.9.2` |
| 11 | [**VaultGate**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/vaultgate/README.md) | IDOR challenges for benchmarking | `172.28.10.2` |
| 12 | [**VaultRip**](https://github.com/CommonHuman-Lab/OctoRig/tree/main/labs/vaultriprange/README.md) | SSH credential-rich target for VaultRip passive and remote harvesting | `172.28.11.2` |
| 13 | **Juice Shop** | OWASP Juice Shop — OWASP Top 10 web vulnerabilities | `172.28.12.2` |
| 14 | **DVWA** | Damn Vulnerable Web App — PHP/MySQL classic | `172.28.13.2` |
| 15 | **Metasploitable2** | Linux VM with intentionally vulnerable services | `172.28.14.2` |
| 16 | **WebGoat** | OWASP WebGoat — lesson-based Java security training | `172.28.15.2` |
| 17 | **HTB Style** | HackTheBox-style CTFd platform + vulnerable challenge | `172.28.16.2`, `172.28.16.3` |
| 18 | **VulnAD** | Vulnerable Active Directory — Samba4 AD with AD attack paths | `172.28.17.2` |