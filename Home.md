# meso-miner documentation

Technical documentation for **meso-miner**, the URNetwork provider that operates on Bittensor Subnet 25.

Every page here mirrors `docs/` in the main repository. If a page and the source disagree, the repository copy is authoritative.

## Getting started

* [Installation](Installation): bare-metal install and post-install setup
* [Alpine Linux (OpenRC)](OpenRC): install and run under OpenRC
* [FreeBSD](FreeBSD): install and run on FreeBSD
* [Docker Deployment](Docker-Deployment): images, environment variables, update behavior
* [Multi-Container Scaling](Multi-Container-Scaling): several containers on one host
* [Adding Proxies](Adding-Proxies): first proxy list and authentication

## Bittensor (Subnet 25)

* [Quick Start](Bittensor-Quick-Start): start here, check where you stand, sign once
* [Operations](Bittensor-Operations): the two tiers, wallet consent, claims, FAQ
* [Head Tier](Bittensor-Head-Tier): the optional advanced tier, most operators can skip it
* [Glossary](Bittensor-Glossary): plain meanings of the words
* [Claim Daemons](Bittensor-Claim-Daemons): automated claiming
* [Fleet](Bittensor-Fleet): head-tier fleet layout
* [Hotkey Delegation](Bittensor-Hotkey-Delegation): delegate signing to another hotkey
* [Multi-Operator](Multi-Operator): more than one operator per host

## Configuration and operations

* [Configuration Reference](Configuration): complete environment variable reference and profiles
* [urnet-tools (Go)](urnet-tools-go): the management CLI
* [Proxy Management](Proxy-Management): add, remove, hot-reload, health, traffic
* [Proxy URL Sources](Proxy-URL-Sources): live proxy feeds
* [High-Volume Performance Tuning](High-Volume-Performance-Tuning): profiles, turbo mode, host tuning
* [Traffic Amplification](Traffic-Amplification): why proxy usage exceeds dashboard credits
* [Node Identity](Node-Identity): dashboard labels and identities
* [Dual-Stack](Dual-Stack): IPv6 support
* [H3 Auto](H3-Auto): HTTP/3 transport behavior

## Diagnostics and reference

* [Troubleshooting](Troubleshooting): common failures and what to check
* [Monitoring](Monitoring): Prometheus metrics and the Grafana bundle
* [HotSwap](HotSwap): updating the provider without a restart
* [Installer Matrix CI](Installer-Matrix-CI): platform coverage of the installer tests
* [Project Structure](Project-Structure): repository layout
