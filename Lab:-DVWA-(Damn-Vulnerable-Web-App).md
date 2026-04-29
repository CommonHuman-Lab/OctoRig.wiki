| | |
|---|---|
| **ID** | 2 |
| **Image** | `vulnerables/web-dvwa:latest` |
| **URL** | `http://127.0.0.1:8080` |
| **Credentials** | `admin` / `password` |
| **Container name** | `octorig-dvwa` |

---

## Start / Stop

```bash
./octorig.sh start 2
./octorig.sh stop 2
```

---

## First Run

On first visit, navigate to `/setup.php` and click **Create / Reset Database** before logging in.

---

## What It Covers

Classic PHP/MySQL training platform. Each vulnerability module has four difficulty levels — **Low**, **Medium**, **High**, and **Impossible** — adjustable from the app's Security settings.

| Module | Notes |
|--------|-------|
| SQL Injection | Manual and blind SQLi |
| SQL Injection (Blind) | Boolean and time-based |
| XSS (Reflected) | GET parameter reflection |
| XSS (Stored) | Persistent XSS via guestbook |
| XSS (DOM) | Client-side source/sink analysis |
| CSRF | Token-less state-changing form |
| File Inclusion | LFI and RFI |
| File Upload | Unrestricted upload → webshell |
| Command Injection | OS command chaining |
| Brute Force | Login form — no lockout at Low |
| Insecure CAPTCHA | Bypass weak CAPTCHA logic |
| Weak Session IDs | Predictable session token generation |

---

## Difficulty Levels

| Level | Description |
|-------|-------------|
| **Low** | No defences — exploit directly |
| **Medium** | Basic filtering — find the bypass |
| **High** | Stronger controls — requires more creativity |
| **Impossible** | Hardened reference implementation — study the source |

Change the level: **DVWA Security** (top nav) → select level → Submit.

---

## Tips

- Compare Low and Impossible source code side by side to understand what proper mitigation looks like
- File upload at Low accepts any extension — upload a PHP webshell and browse to `/hackable/uploads/`
- Blind SQLi at Low is a good `sqlmap` practice target:
  ```bash
  sqlmap -u "http://127.0.0.1:8080/vulnerabilities/sqli_blind/?id=1&Submit=Submit" \
    --cookie="PHPSESSID=<your_session>;security=low" --dbs
  ```
