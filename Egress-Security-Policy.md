# Egress security policy

The provider inspects the traffic it relays against a layered policy. This is deep packet inspection (DPI). The provider looks past the IP header into the transport payload.

Each packet gets one of three verdicts (`ip_security.go`):

- **allow**: the packet passes.
- **drop**: the packet is discarded without a report.
- **incident**: the packet is dropped, and the event is counted and reported.

The policy applies when the provider relays for other users. In the `Network` provide mode, the provider's own traffic skips it. A destination that is not a public unicast address is an incident.

## The egress layers

Layers run in order. The first layer that decides wins.

### 0. SMTP policy

The SMTP guard runs before the general policy on every egress path. The provider ingress applies the same rules (`ip_smtp_policy.go`).

- Port 25 routes locally. It never reaches a provider.
- Port 465 must start with a TLS ClientHello. Plaintext is reset and dropped.
- Port 587 allows only a bounded EHLO, HELO, QUIT and STARTTLS exchange. Transaction and auth commands are refused until STARTTLS. A ClientHello must follow STARTTLS.
- On the provider ingress, flows are keyed by the authenticated client. One client cannot affect another client's flow.

The guard tracks at most 1024 flows. It validates retransmissions. Gaps and stream splices fail closed. A rejection sends a TCP reset once. The flow is then latched, and later packets are dropped silently.

Eviction spares flows that are already in the secure phase. A guard at its cap does not reset a valid session. The secure-phase sequence offset uses unsigned 32-bit arithmetic, so TLS flows work past 2 GiB.

### 1. Endpoint reputation and port policy (CFAA)

This layer is static and cheap (`ip_security_cfaa.go`). It checks two things.

**Blocked addresses.** The provider ships a packed blocklist of 48,764 IPv4 ranges and 539 IPv6 ranges (`ip_security_cfaa_block.go`). Public threat-intelligence feeds supply them. The tables are sorted and do not overlap, so lookup is a binary search. An IPv4-mapped IPv6 address is judged as the IPv4 address it wraps.

**Port policy.** The blocklist wins first. Then the port decides:

| Port or range | Verdict |
|---|---|
| 6881-6889, 6969, 1337, 9337, 2710 (BitTorrent) | drop |
| 123, 500, 4500 (NTP, IKE) | allow, never inspected further |
| 53 over UDP | allow, never inspected further |
| 53 over TCP | drop |
| 443, 853, 465, 993, 995, and 587 over TCP | pass to DPI |
| 80 over TCP | pass to DPI |
| 80 over UDP | drop |
| Any other port below 1024 | drop |
| Ports 1024 and up | pass to DPI |

ICMP has no port. It is allowed after the blocklist check. A named exception covers Telegram call reflectors on ports 595 to 599, and the blocklist still wins over it.

### 2. Stateful payload inspection (DMCA)

Traffic with no static verdict goes to the stateful detector (`ip_security_dmca.go`). It tracks flows and reads the first packets of each one.

It detects BitTorrent from the wire format:

- BEP 3 peer wire and HTTP tracker traffic.
- BEP 5 DHT (KRPC).
- BEP 15 UDP trackers.
- BEP 29 uTP.

A positive BitTorrent signature is an incident by default. The packet is dropped and reported.

An entropy heuristic is the backstop for obfuscated BitTorrent, such as MSE/PE over TCP and encrypted uTP over UDP. A flow that looks fully random is dropped. Defaults are:

- It decides after 3 payloads.
- It needs a payload of at least 32 bytes.
- It needs normalized entropy of at least 0.85.
- It tracks up to 65,536 flows, and idle flows expire after 300 seconds.

### 3. Exemptions from the heuristic

Legitimate encrypted traffic must not look like obfuscated BitTorrent. Three groups are recognized and let through.

**Web standards** (`ip_security_webstandard.go`). Clean-room matchers cover TLS (RFC 8446, 5246), DTLS (RFC 6347, 9147), QUIC (RFC 9000, 9369), STUN (RFC 8489), TURN (RFC 8656), and RTP and RTCP (RFC 3550).

**Application standards** (`ip_security_appstandard.go`). Positive detectors cover WireGuard, OpenVPN, RTMP, Monero Levin, RakNet, Ethereum devp2p, and WhatsApp's Noise transport.

**Provider-scoped exceptions.** Gaming and messaging exceptions need three things together: the vendor's own destination prefixes, the transport, and a documented port. A port alone never qualifies. Steam and WhatsApp are covered.

## The ingress check

Ingress mirrors the CFAA layer on the source endpoint. A packet from a blocked address, or from a port the port policy drops, is refused before it reaches the relay path. The provider ingress also applies the SMTP guard.

## Operator settings

The blocklist and the detectors are compiled in. Two environment variables change DPI behavior:

| Variable | Default | Effect |
|---|---|---|
| `URNETWORK_DPI_ADMITS` | on | Set to `off` to turn off the web-standard, application-standard, gaming and messaging admits. The encrypted heuristic then drops those protocols again. |
| `URNETWORK_DPI_PRIVILEGED_BT` | off | Set to `1` to inspect privileged ports for BitTorrent signatures. This adds drops on busy ports. |

The provider logs both values at startup in a `[security] dpi configuration` line.

## Why it matters

Every operator should know what traffic their box carries.

- The CFAA layer keeps the provider from relaying to known malicious infrastructure.
- The DMCA layer keeps the provider from carrying BitTorrent. That draws abuse complaints fast.
- The exemptions keep normal HTTPS, calls, VPNs and games from being dropped by mistake.

## Related

- [Proxy admission pipeline](Proxy-Admission-Pipeline): how the provider vets proxies.
- [Configuration reference](Configuration)
