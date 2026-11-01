# Operational monitoring

This page names the log lines that show a healthy high-volume node. It also points to the metrics endpoint for fleet views.

## High-signal log lines

These lines log at the default level. You do not need verbose debugging to see them.

- **`[net][s]select`**: a control-plane dial finished. The line shows the dialer and `dur=` in milliseconds. A failed dial adds `= <error>`. A healthy node shows a steady stream of these.
- **`[contract] acquired`**: the provider got a contract. A line starting with `💚` marks it.
- **`[contract] denied`**: the platform refused a contract. The line shows the reason and the destination.
- **`oob err`**: a signaling failure. During a control-API outage the provider rate-limits this line and adds a `(N suppressed)` count.

`[net][s]select` is control-plane activity. It is not a measure of relayed traffic. See [Troubleshooting](Troubleshooting) for what specific `oob err` values mean.

> [!NOTE]
> `[contract]create` exists in the code, but at verbosity level 1. It does not appear in a default log.

## Watching traffic and the fleet

Nothing listens on a port by default. The provider serves Prometheus metrics when you turn them on:

```bash
urnet-tools metrics on
```

Then start the monitoring bundle (Prometheus and Grafana) on any machine that can reach your nodes. One Grafana page shows the whole fleet. The steps are in [Monitoring](Monitoring).

In Docker, set `URNETWORK_METRICS` instead. See [Docker Deployment](Docker-Deployment).

`ENABLE_VNSTAT` is still accepted so old compose files keep working. It starts nothing. It logs a warning that vnStat was removed.
