Common issues and fixes when running OctoRig.

---

## Docker

| Symptom | Fix |
|---------|-----|
| `Docker daemon is not running` | `sudo systemctl start docker` (Linux) or start Docker Desktop (macOS) |
| `permission denied while trying to connect to the Docker daemon` | Add your user to the docker group: `sudo usermod -aG docker $USER` then re-login |
| `docker: command not found` | Install Docker — see [Installation](Installation) |
| Container starts but immediately exits | Check logs: `docker logs octorig-<name>` |

---

## Port Conflicts

**Symptom:** `bind: address already in use` or lab starts but service is unreachable.

**Fix:** Find what's using the port:

```bash
ss -tlnp | grep <port>
# or
lsof -i :<port>
```

Then either stop the conflicting process or change the lab's `HOST_PORT` at the top of `labs/<labname>.sh`:

```bash
HOST_PORT=9001   # change from default
```

---

## Image Pull Failures

| Symptom | Fix |
|---------|-----|
| `pull access denied` or `manifest unknown` | Check internet connectivity; some community images (Kioptrix) may be removed — see [Lab: Kioptrix](Lab-Kioptrix) for the fallback note |
| Pull hangs indefinitely | Docker Hub rate limit — authenticate: `docker login` |
| Slow pull | Expected on first run — Metasploitable2 is ~700 MB |

---

## Port Readiness Timeout

**Symptom:** `Timed out waiting for port` — lab script exits before the service is ready.

**Causes and fixes:**

- Container is still starting — wait 30s and run `./octorig.sh start <id>` again
- Image failed to launch correctly — check `docker logs octorig-<name>`
- Port mismatch — verify the container actually exposes the expected port: `docker port octorig-<name>`

---

## VulnAD / Samba4

| Symptom | Fix |
|---------|-----|
| LDAP bind fails immediately after start | Samba4 provisioning takes 15–30s — wait and retry |
| `NT_STATUS_CONNECTION_REFUSED` on SMB | Container not fully up yet — check `docker logs octorig-vulnad` |
| Kerberos errors | Ensure `127.0.0.1` resolves correctly and no local Kerberos conflicts on port 88 |
| `bloodhound-python` fails to connect | Use `-ns 127.0.0.1` explicitly; some systems route DNS differently |

---

## netcat Missing

**Symptom:** `nc: command not found` — `wait_for_port` fails in lab scripts.

```bash
# Debian/Ubuntu
sudo apt install netcat-openbsd

# macOS
brew install netcat
```

---

## General Debug Steps

1. Check container logs:
   ```bash
   docker logs octorig-<name>
   ```

2. List all OctoRig containers (running and stopped):
   ```bash
   docker ps -a --filter "name=octorig-"
   ```

3. Force remove a stuck container:
   ```bash
   docker rm -f octorig-<name>
   ```

4. Verify Docker is healthy:
   ```bash
   docker info
   docker run --rm hello-world
   ```
