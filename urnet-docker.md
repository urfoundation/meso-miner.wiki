# urnet-docker (host-side tool)

`urnet-docker` manages provider containers from the Docker host. It does not run inside a container. It finds containers by the JWT inside them. It runs commands through `docker exec`. It can update its own binary and, with a target, a container's provider in place.

Install it on the host:

```bash
curl -fSsL https://raw.githubusercontent.com/urfoundation/meso-miner/refs/heads/main/scripts/install-urnet-docker.sh | sh
```

## Commands

| Command | What it does |
|---|---|
| `providers` (`list`, `ps`) | List provider containers, identified by the in-container JWT. |
| `status [target]` | Show one container: image, state, state dir, network identity, JWT expiry. |
| `top [target]` | Open a live full-screen dashboard for one container. |
| `sn-status [target]` | Show Subnet 25 rank, coldkey and miner status. Supports `--json`. |
| `start`, `stop`, `restart [target]` | Control the container. Each asks for a typed `yes` unless you pass `-f`. |
| `logs [target] [N]` | Follow logs. The default is the last 250 lines. It streams `/dev/shm/urnetwork.log` when RAM logs are on. Otherwise it uses `docker logs`. |
| `exec [target] [--] <cmd...>` | Run a command inside the container. Target flags go before the command. Use `--` so the inner flags pass through. |
| `update` | With no target, update the host `urnet-docker` binary. With a target, update that container's provider in place. |
| `idle-update` | Wait for a quiet traffic window, then update the provider in place. |
| `version` | Print the tool version. |
| `auth`, `choose-network`, `summary`, `session` | Run the container's own `urnet-tools` command. |
| `set`, `rename`, `fast-auth`, `self-heal`, `direct`, `usage` | Config and automation commands. Run `urnet-docker help <command>` for each. |

Example for `exec`:

```bash
urnet-docker exec --unit urfix -- urnet-tools proxy add --proxy_file=/tmp/p.txt
```

### Proxy commands

All of these target the provider inside a container.

| Command | What it does |
|---|---|
| `proxy add <file>` | Copy a host proxy file into the container and add it. |
| `proxy paste` | Ingest raw proxies from stdin, a file or a URL. |
| `proxy clear` | Remove all configured proxies. |
| `proxy remove [proxies...] [--all]` | Remove specific proxies, or all. |
| `proxy add-source <url>`, `proxy remove-source <url>` | Manage URL proxy sources. |
| `proxy refresh [--force]` | Hot-reload without a restart. See [Proxy hot-reload](Proxy-Hot-Reload). |
| `proxy remove-dead` | Remove dead and degraded proxies. |
| `proxy trim <N\|off>` | Hold running proxies at N. The worst-graded go first. `off` clears the cap. |
| `proxy health`, `proxy traffic`, `proxy summary` | Show health, bandwidth and a summary. |
| `proxy audit`, `proxy exclude` | Manage the audit engine and exclusion patterns. |

## Targeting

Name the container when more than one exists. Both `--flag value` and `--flag=value` work.

- `--unit <name>`: the container name.
- `--network <name>`: the JWT network name.
- `--network-id <id>`: the JWT network id. Use it when two providers share a network name.
- `--state-dir <dir>`: the state directory inside the container.

You can also give a bare container name as an argument. One container needs no flag. With several containers and no target, an interactive picker opens.

## Relation to urnet-tools

`urnet-tools` manages providers that run as a service on the host. `urnet-docker` manages providers in containers. Most `urnet-docker` commands run the matching `urnet-tools` command inside the container. See [urnet-tools (Go)](urnet-tools-go) for the full reference, and [Docker Deployment](Docker-Deployment) for container setup.

## Safety

- `-n` or `--dry-run` prints the plan without acting. `-f` or `--force` skips the confirm gate.
- A bare name that matches no container is refused. The tool does not guess.
- `update` with no target never touches a container. Only an explicit target does.
- `self-update` and `selfupdate` are host-only. They never take a target.

## Unverified

- Whether `exec` refuses to run inside a container. The tool is built for the host, but I did not find a guard.
- Whether the picker needs a TTY, and what happens without one on a multi-container host.
