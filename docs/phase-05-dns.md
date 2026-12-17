# Phase 5: Two DNS servers

## Why
One DNS server is a single point of failure. If it goes down, every device in the house loses name resolution, even though the internet itself still works.

## What I built
- **Primary:** Technitium DNS in a container. It is authoritative for my internal zone and blocks a public "fakenews + gambling" hosts list. External lookups are forwarded over DNS-over-HTTPS.
- **Secondary:** a second Technitium instance on a different Proxmox node, built from my golden template with the same Docker baseline.
- **Zone sync:** standard AXFR, allowed only to the secondary's IP, plus NOTIFY so changes push immediately.
- **Same policy on both:** same upstream (DoH), same blocklist, same DNSSEC validation, serve-stale and QNAME minimization. Without this, a client that fails over to the secondary would quietly skip the blocklist.
- **DHCP:** every VLAN hands out both servers. Each locked-down zone (Guest, Lab, IoT, Wi-Fi) has a firewall rule allowing DNS to exactly those two IPs on port 53 and nothing else.

## How I tested it
- Answers compared name by name between the two servers: identical.
- The secondary answers authoritatively (`aa` flag) and refuses zone transfers to anyone else.
- From a throwaway client namespace on each VLAN, both servers answer and everything else stays blocked.

## Lessons
- **A secondary that forwards to the primary isn't redundancy.** My first build forwarded to the primary, so it would have failed together with it. Give it its own upstream.
- **Load the settings form before you save it.** The Technitium web UI saves the whole form at once. Saving before the form has loaded would blank every other setting.
- **Use the API, not the browser.** For firewall and DHCP changes I switched from clicking through the controller UI to the UniFi Network integration API. It's faster and reproducible: back up the objects as JSON, apply the change, and keep the backup to roll back.
