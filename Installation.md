## Requirements

| Requirement | Notes |
|-------------|-------|
| **Docker** | Daemon must be running — verify with `docker info` |
| **Bash** | 4.0 or newer |
| **netcat (`nc`)** | Used internally to poll port readiness |
| **Internet access** | Required on first run to pull Docker images |

---

## Install

```bash
git clone https://github.com/CommonHuman-Lab/OctoRig.git
cd OctoRig
chmod +x octorig.sh labs/*.sh
```

---

## First Run

```bash
./octorig.sh
```

On first run, Docker will pull each lab image from the registry. Pull times depend on your connection — Metasploitable2 is the largest (~700 MB).

To pre-pull all images without starting labs:

```bash
./octorig.sh list   # confirm what's available
./octorig.sh start all
```

---

## Docker Setup (Linux)

```bash
# Install Docker
sudo apt update && sudo apt install -y docker.io

# Start and enable the daemon
sudo systemctl enable --now docker

# Allow your user to run Docker without sudo (re-login after)
sudo usermod -aG docker $USER
```

Verify:

```bash
docker info
```

---

## Docker Setup (macOS)

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and ensure it is running before launching any lab.

---

## netcat

If `nc` is missing:

```bash
# Debian/Ubuntu
sudo apt install netcat-openbsd

# macOS
brew install netcat
```

---

## Permissions

All lab scripts must be executable:

```bash
chmod +x octorig.sh labs/*.sh
```

---

## Next Steps

- [Lab Manager](Lab-Manager) — learn how to start, stop, and check labs
- [Labs Overview](Labs-Overview) — see what each lab covers
