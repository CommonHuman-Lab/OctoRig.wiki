| | |
|---|---|
| **ID** | 4 |
| **Image** | `webgoat/webgoat:latest` |
| **WebGoat URL** | `http://127.0.0.1:8888/WebGoat` |
| **WebWolf URL** | `http://127.0.0.1:8888/WebWolf` |
| **Credentials** | Register a new account on first visit |
| **Container name** | `octorig-webgoat` |

---

## Start / Stop

```bash
./octorig.sh start 4
./octorig.sh stop 4
```

---

## What It Covers

WebGoat is a deliberately insecure Java web application by OWASP. Unlike DVWA, it uses a **structured lesson format** — each module includes reading material, hints, and graded exercises. Closest open-source equivalent to PortSwigger Web Academy.

| Category | Modules |
|----------|---------|
| Injection | SQL injection, XXE |
| Broken Authentication | JWT attacks, password reset |
| XSS | Reflected, stored, DOM |
| Insecure Direct Object References | IDOR via predictable references |
| SSRF | Server-side request forgery |
| Path Traversal | Directory traversal via file parameters |
| Cryptography | Encoding vs encryption, hash cracking |
| HTTP Basics | Request/response fundamentals |
| Access Control | Missing function-level access control |

---

## WebWolf

WebWolf is a companion application that simulates an attacker-controlled server. It is used in lessons that require:

- Receiving out-of-band HTTP requests (SSRF, XXE)
- Hosting payloads
- Capturing exfiltrated data

Access it at `http://127.0.0.1:8888/WebWolf` with the same credentials as WebGoat.

---

## Tips

- Progress is saved per session — stopping the container resets everything
- The hint system reveals partial solutions; use it when stuck rather than looking up full walkthroughs
- JWT lessons cover `alg:none`, weak secret brute-force, and kid injection — worth doing in order
- The SQL injection lessons build from basic UNION attacks to blind extraction

---

## Suggested Learning Path

1. **HTTP Basics** — understand request/response flow
2. **SQL Injection** — work through all sub-lessons
3. **XSS** — reflected → stored → DOM
4. **JWT** — all three attack types
5. **SSRF + XXE** — use WebWolf to receive callbacks
