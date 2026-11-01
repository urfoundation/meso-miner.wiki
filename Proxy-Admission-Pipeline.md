# Proxy admission pipeline

This page explains how the provider decides which proxies to trust. URL-sourced proxies are probed and graded before they enter the pool. The auth gate below applies to every proxy.

## The three-stage probe

The provider checks each URL-sourced candidate in three stages (`provider/proxy_probe.go`). The reaper runs the same probe again later on stale entries. A proxy that was good and now fails TLS verification is demoted.

1. **SOCKS5 greeting.** The provider sends a SOCKS5 greeting. It expects a valid version reply and an acceptable auth method. Anything else is rejected.
2. **SOCKS5 CONNECT to the API.** The provider asks the proxy to open a tunnel to `api.bringyour.com:443`. A proxy that cannot reach the API is classed as SOCKS5-only. It is not admitted.
3. **TLS handshake through the proxy.** After the tunnel opens, the provider runs a real TLS handshake with the API host. It checks the server name and uses the system root store. The minimum version is TLS 1.2.

Stage 3 catches intercepting proxies. A transparent proxy relays the handshake, and it passes. A proxy that ends TLS itself presents its own certificate. Verification fails. The proxy is classed `probeTLSFailed` and is never admitted. It goes to the failure and blacklist lifecycle instead.

An intercepting proxy could read every byte of client traffic it relays. This stage makes that visible.

## The probe target table

A separate table probe checks that a proxy reaches the open internet (`ip_probe_targets.go`, `provider/proxy_table_probe.go`). The table holds **150 targets**:

- **127 health hostnames**, dialed on port 443. These are ordinary, widely reachable sites.
- **23 DNS resolver IPs**, queried on port 53.

Each pass takes a block of the table. The block start comes from a seed, so the choice is deterministic. Two clients that probe the same provider test the same targets. Consecutive passes use disjoint blocks and walk the whole table over time.

Scoring uses positive evidence only. A successful TCP handshake proves reachability. Silence never convicts. The probe does not resolve names itself. Resolution happens outside the probed channel, so a provider with broken DNS cannot fail a test that was not about DNS.

### Why reputation sites are absent

The original list also had a reputation class: Akamai, Reddit, Epic, Stack Overflow, Reuters, Etsy, Ecosia and Canva. Those sites are left out at compile time. No setting turns them back on.

Automated probing of reputation-sensitive sites is the traffic pattern that gets an egress IP listed. The table ships with the health and DNS classes only.

## The auth admission gate

Admitted candidates do not all authenticate at once. A weighted lottery hands out auth slots (`provider/proxy_admission_gate.go`).

Each waiting proxy holds a ticket weight of `1 / (failures + 1)`. An untried proxy is heavily favored. A proxy with many failures still has a chance, but a small one. Dead proxies cannot starve the queue, and they still get to retry.

A semaphore caps in-flight auth attempts at **5**. The rate limiter sets how fast attempts are released. The semaphore sets how many run at once. A slow proxy cannot pile up parallel connections to the API.

## The outcome

A proxy that passes the probe and wins an auth slot is then graded A to F. See the Stage-1 Quality Gate section in [Proxy URL Sources](Proxy-URL-Sources). A URL-sourced proxy that fails a probe stage is not admitted.
