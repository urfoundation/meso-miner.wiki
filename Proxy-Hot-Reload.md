# Proxy hot-reload

The provider adds and removes proxies in a running process. It does not restart. Proxies that did not change keep their sessions and their warm state.

## How it works

A trigger file at `~/.urnetwork/proxy.reload` holds a sequence number. A watcher goroutine reads it every 2 seconds. When the number changes, the provider runs `reload()`. The reload compares the desired proxy set with the running set and applies the difference.

```text
urnet-tools proxy refresh
        |
        v
~/.urnetwork/proxy.reload  (sequence number incremented)
        |
        v  (within about 2 seconds)
watcher sees the new number
        |
        v
reload() compares desired set and running set
        |
        +-- added proxies   -> new goroutines, staggered start
        +-- removed proxies -> drained, then cancelled
```

Writes to the trigger file are debounced to one per 30 seconds. Many callers can ask for a reload in a burst. The watcher still sees one change.

## What the desired set contains

The desired set is the union of two sources:

- The file source: the `--proxy_file` (or `--file`) flag, or the `PROXY_FILE` environment variable. Without any of these, the provider reads its internal list at `~/.urnetwork/proxy`.
- The URL cache from your [URL proxy sources](Proxy-URL-Sources).

## What a reload does

1. It reads the file source and merges the URL cache.
2. It finds proxies that are new, gone, or have new credentials.
3. **Added proxies** start in their own goroutines. They use the same jittered stagger as startup, so a big batch does not hit the platform at once. A proxy that is still in its give-up backoff is held back, not started.
4. **Removed proxies** with no clients stop at once. Proxies with active clients drain first. The last client leaves, then the goroutine stops.
5. **Proxies with changed credentials** restart in the same pass with the new login. They never drain, because the old login is the reason for the change.
6. **Unchanged proxies** are not touched.
7. The provider prunes `proxy.state` to the full desired set and writes it to disk. A stale entry for a proxy that is no longer desired does not survive the next reload.

A reload ends with a summary line in the log:

```text
[proxy] reloaded: +12 added, -3 removed
```

The real line carries more detail, such as the source of each addition, deferred counts, and the time taken. The `reloaded: +N added, -M removed` text stays in it.

## Triggering a reload

On a host that runs the provider as a service:

```bash
# Edit your proxy file, then:
urnet-tools proxy refresh
```

`proxy refresh` also re-reads URL sources. If the warm-up lockout refuses it, pass `--force`.

In Docker, mount `/root/.urnetwork` as a volume so state survives. Then run the command through the host tool or `docker exec`:

```bash
urnet-docker proxy refresh --unit urfix
docker exec urfix urnet-tools proxy refresh
```

See [Docker Deployment](Docker-Deployment) for the container setup.

## The hourly reconciler

The provider also writes a reload trigger once every hour, whether or not anything asked for one. It is always on. No setting turns it off.

A reload only runs on a trigger. After a mass failure, such as a short backend outage, proxies that you still want can stay out of the running set. Nothing else would schedule a reload to bring them back. The hourly trigger closes that gap.

The reconciler is cheap when nothing is wrong. The running set already matches the desired set, so the log shows `+0 added, -0 removed`.

## Safety rules

| Situation | Behavior |
|---|---|
| The proxy file is unreadable at reload time | The reload is skipped with a log line. Running proxies are untouched. |
| A reload is already running | The new reload waits for the slot, up to 10 minutes. After that it is skipped. The watcher retries the trigger on a later tick. |
| Another process holds `proxy.lock` | The reload is skipped with `reload skipped: reload already in progress`. The trigger is retried. |
| A reload runs longer than 20 minutes | A watchdog asks for a [hot restart](Hot-Restart), if hot restart is enabled. |
| The source is configured but now has zero proxies | The reload logs `0 proxies found in source` and stops the proxies that source supplied. Proxies with clients drain first. |
| `proxy_url.json` is unreadable | The state prune is skipped for that cycle. URL proxies keep running. |
| The provider restarts | It reads the sources fresh at startup. |

> [!WARNING]
> An empty source file removes every proxy that file supplied. A reload does not treat a wiped file as an accident. Keep a backup of your proxy file before you edit it.

## Identity rule

The provider identifies a proxy by its `host:port` address. The same address with the same credentials is unchanged. The same address with new credentials is a credential rotation.
