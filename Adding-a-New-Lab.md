Labs are self-contained Bash scripts in the `labs/` directory. Each script handles `start`, `stop`, and `status` actions and is registered in the main `octorig.sh` entrypoint.

---

## 1. Create the Lab Script

Create `labs/mylab.sh`:

```bash
#!/usr/bin/env bash
LAB_NAME="My Lab"
CONTAINER_NAME="octorig-mylab"
HOST_PORT=9000

source "$(dirname "$0")/_common.sh"
require_action "${1:-}"

case "$1" in
  start)
    ensure_container_gone "$CONTAINER_NAME"
    docker pull myimage:latest
    docker run -d \
      --name "$CONTAINER_NAME" \
      -p "${HOST_PORT}:80" \
      myimage:latest
    wait_for_port 127.0.0.1 "$HOST_PORT" 60
    INFO_LINES=(
      "URL|http://127.0.0.1:${HOST_PORT}"
      "Credentials|admin / password"
      "Stop|./octorig.sh stop <id>"
    )
    access_card INFO_LINES
    good "$LAB_NAME is up!"
    ;;
  stop)
    docker rm -f "$CONTAINER_NAME" &>/dev/null \
      && good "Stopped." \
      || warn "Not running."
    ;;
  status)
    container_status "$CONTAINER_NAME"
    ;;
esac
```

Make it executable:

```bash
chmod +x labs/mylab.sh
```

---

## 2. Register in `octorig.sh`

Open `octorig.sh` and add an entry to the `LABS` array:

```bash
LABS=(
  "1|Juice Shop|juiceshop.sh|OWASP Top 10 + 82 challenges"
  "2|DVWA|dvwa.sh|PHP/MySQL classic vulnerable app"
  ...
  "8|My Lab|mylab.sh|Short description of what it covers"
)
```

Format: `ID|Display Name|Script Filename|Description`

---

## 3. Test It

```bash
./octorig.sh list           # confirm it appears
./octorig.sh start 8        # start it
./octorig.sh status         # verify container is running
./octorig.sh stop 8         # stop it
```

---

## `_common.sh` Helper Reference

All lab scripts source `labs/_common.sh` which provides:

| Function | Description |
|----------|-------------|
| `good <msg>` | Print `[+] msg` in green |
| `bad <msg>` | Print `[-] msg` in red |
| `info <msg>` | Print `[*] msg` in gray |
| `warn <msg>` | Print `[!] msg` in yellow |
| `header <msg>` | Print a bold green section header prefixed with the lab name |
| `access_card <array>` | Print a formatted access-info box after lab start |
| `wait_for_port <host> <port> [timeout]` | Poll until a port is open (default 60s) |
| `ensure_container_gone <name>` | Remove a container if it exists (running or stopped) |
| `container_status <name>` | Report current state of a named container |
| `require_action <arg>` | Exit with usage if arg is not `start`/`stop`/`status` |

---

## Multiple Containers

Some labs (e.g. HTB Style) run more than one container. Just add multiple `docker run` calls and a `wait_for_port` check for each:

```bash
start)
  ensure_container_gone "octorig-mylab-db"
  ensure_container_gone "octorig-mylab-app"

  docker run -d --name "octorig-mylab-db" \
    --network octorig-net \
    postgres:14

  docker run -d --name "octorig-mylab-app" \
    --network octorig-net \
    -p 9000:80 \
    myapp:latest

  wait_for_port 127.0.0.1 9000 60
  ...
```

---

## Tips

- Use `ensure_container_gone` at the top of every `start` block — it makes `start` idempotent
- `wait_for_port` polls TCP — make sure the service actually listens on the port you're checking
- Keep `HOST_PORT` at the top of the file so it's easy to override for port conflicts
