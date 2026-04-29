All labs run as named Docker containers with the `octorig-` prefix. Each is self-contained — start and stop independently.

> **Warning:** All labs contain intentionally vulnerable software. Run in an isolated environment. Do not expose on a public network.

---

## Lab Table

| ID | Name | Image | Port(s) | Credentials |
|----|------|-------|---------|-------------|
| 1 | [Juice Shop](Lab-Juice-Shop) | `bkimminich/juice-shop:latest` | `3000` | `admin@juice-sh.op` / `admin123` |
| 2 | [DVWA](Lab-DVWA) | `vulnerables/web-dvwa:latest` | `8080` | `admin` / `password` |
| 3 | [Metasploitable2](Lab-Metasploitable2) | `tleemcjr/metasploitable2:latest` | `8081`, `2222`, `445`, `3306`, `5900`, `6667` | `msfadmin` / `msfadmin` |
| 4 | [WebGoat](Lab-WebGoat) | `webgoat/webgoat:latest` | `8888` | Register on first visit |
| 5 | [HTB Style](Lab-HTB-Style) | `ctfd/ctfd` + `vulhub/struts2` | `8000`, `8090` | Setup wizard on first visit |
| 6 | [Kioptrix](Lab-Kioptrix) | community image | `8082`, `4445` | — |
| 7 | [VulnAD](Lab-VulnAD) | custom Samba4 build | `389`, `88`, `4445` | `Administrator` / `P@ssw0rd123!` |

---

## Coverage Summary

| Lab | SQLi | XSS | RCE | Auth | AD / Kerberos | Network |
|-----|------|-----|-----|------|---------------|---------|
| Juice Shop | ✓ | ✓ | | ✓ | | |
| DVWA | ✓ | ✓ | ✓ | ✓ | | |
| Metasploitable2 | | | ✓ | ✓ | | ✓ |
| WebGoat | ✓ | ✓ | | ✓ | | |
| HTB Style | | | ✓ | | | |
| Kioptrix | | | ✓ | | | ✓ |
| VulnAD | | | | ✓ | ✓ | ✓ |

---

## Quick Reference — Start All

```bash
./octorig.sh start all
```

All labs start in sequence. Failures are non-fatal — the script warns and continues.
