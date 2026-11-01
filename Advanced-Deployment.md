# Advanced deployment

This page covers Docker flags for long-running and high-volume nodes. For images, auth modes and updates, see [Docker Deployment](Docker-Deployment).

## 1. Log growth

The provider can log a lot. Pick one approach.

**Docker log rotation** keeps logs on stdout:

```bash
--log-driver=json-file \
--log-opt max-size=10m \
--log-opt max-file=3
```

This caps each file at 10 MB and keeps three files. Older history is lost once the cap is hit.

**RAM logging** keeps log I/O off disk. It suits high volume:

```bash
-e URNETWORK_RAMLOGS=1
```

The provider writes to `/dev/shm/urnetwork.log`, which is RAM-backed. Tail it with:

```bash
docker exec -it <container_name> tail -F /dev/shm/urnetwork.log
```

> [!NOTE]
> `URNETWORK_RAMLOGS=1` and Docker `--log-opt` are mutually exclusive. With RAM logging, nothing goes to stdout, so the log driver has nothing to capture. Remove `--log-driver` and `--log-opt` when you turn it on.

## 2. CPU limits

The `--cpus` flag caps the container's CPU quota:

```bash
--cpus=1.0
```

> [!IMPORTANT]
> A CPU cap protects other services on the host. It does not make the provider more stable. A cap that is too tight can starve the signaling layer. That causes contract timeouts (`oob err = Timeout`) and dropped connections. Set a cap only after you have measured the provider staying under it.

## 3. Environment variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ENABLE_VNSTAT` | none | Retired. Old compose files still work. It starts nothing and logs a warning. Use Prometheus `/metrics` ([Monitoring](Monitoring)). |
| `ENABLE_IP_CHECKER` | `false` | If `true`, the container runs an external IP-checker script at startup and logs your public IP. It helps debug NAT problems. |
| `BUILD` | `stable` | `stable`, `nightly` or `jwt`. It picks the startup script and auth mode. |

The full list is in [Docker Deployment](Docker-Deployment).

## 4. System privileges

- `--cap-add=NET_ADMIN` and `--cap-add=NET_RAW`: the container needs both to manage the network stack.
- `--sysctl net.ipv4.ip_forward=1`: enables IP forwarding in the container.

The Docker examples in [Docker Deployment](Docker-Deployment) set all three.

## Unverified

- The "1,000+ concurrent proxies" threshold for dropping the CPU cap is not in this tree. This page does not repeat it.
- The code does not say why `NET_ADMIN`, `NET_RAW` and `ip_forward` are needed. The examples and CI set them.
