`octorig.sh` is the main entrypoint for OctoRig. It manages all lab containers through a simple interactive prompt or direct CLI arguments.

---

## Interactive Mode

```bash
./octorig.sh
```

Drops into a prompt:

```
lab>
```

Available commands at the prompt:

| Command | Description |
|---------|-------------|
| `list` | List all available labs with their IDs |
| `status` | Show all running `octorig-*` containers |
| `start <id>` | Start a specific lab by ID |
| `stop <id>` | Stop and remove a specific lab |
| `start all` | Start every lab in sequence |
| `stop all` | Stop and remove all lab containers |
| `help` | Show command reference |
| `quit` | Exit the prompt |

---

## Non-Interactive Mode

All commands can be passed as arguments — no prompt is opened. Useful for scripting and CI.

```bash
./octorig.sh list
./octorig.sh status
./octorig.sh start 1
./octorig.sh stop 1
./octorig.sh start all
./octorig.sh stop all
./octorig.sh help
```

---

## Container Naming

All lab containers use the `octorig-` prefix:

```
octorig-juiceshop
octorig-dvwa
octorig-metasploitable
octorig-webgoat
octorig-ctfd
octorig-struts2
octorig-kioptrix
octorig-vulnad
```

This makes them easy to identify and manage independently with standard Docker commands:

```bash
docker ps --filter "name=octorig-"
docker logs octorig-vulnad
docker exec -it octorig-juiceshop sh
```

---

## Start Behaviour

Each `start` command:

1. Removes any existing container with the same name (clean slate)
2. Pulls the image if not already cached
3. Runs the container with the configured port mappings
4. Polls the target port until the service is ready (or times out after 60s)
5. Prints an access card with URLs and credentials

---

## Stop Behaviour

Each `stop` command runs `docker rm -f <container>`. **No data is persisted** between runs — every `start` is a fresh container.

---

## Checking Status

```bash
./octorig.sh status
```

Lists all running `octorig-*` containers with current state and exposed ports via `docker ps`.

---

## See Also

- [Labs Overview](Labs-Overview)
- [Adding a New Lab](Adding-a-New-Lab)
