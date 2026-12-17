# Phase 3: Zone-based firewall (in progress)

**Goal:** move from one allow-all zone to default-deny zones, with only the flows each network needs.

## Approach
- Take a controller backup and confirm a cloud/console fallback path before any change.
- Create one zone per network. New zones start out blocked from every other zone except Internet and Gateway.
- Move **one network at a time**, add explicit allow rules, and **test from that network** before moving the next.
- Order: Guest, IoT, Lab, Wireless, Servers, Trusted. Management stays in the core zone.

## Testing method
Testing from a laptop only proves what the laptop can reach. To see what a device *on that VLAN* can reach, a throwaway test client is created on the management VM:
- a VLAN sub-interface plus a macvlan with a fixed, locally administered MAC
- inside its own network namespace
- with a static address outside the DHCP pool

It probes every allowed and denied flow, prints expected vs actual, and deletes itself. Control probes from the management network show the targets are up, so "blocked" really means blocked.

## What each zone got so far
| Zone | Allowed | Denied |
|---|---|---|
| IoT | Internet; DNS; the media server and request app on their single ports | Everything else internal; the gateway's admin UI/SSH on **every** gateway address; client-to-client on Wi-Fi |
| Guest | Internet; DNS | Everything internal; gateway admin; client-to-client |
| Lab | Internet; DNS | Everything internal; gateway admin |
| Wireless | Internet; DNS (more in progress) | Everything internal not explicitly allowed |

Phones on the trusted Wi-Fi may start connections *to* IoT devices (casting). IoT can only reply.

## Lessons learned
- **A missing VLAN on one trunk end looks like a DHCP failure.** IoT clients got link-local addresses: the VLAN had been left off a custom tagged-VLAN list on *both* ends of the gateway-to-switch link. Checking each hop, both sides, found it.
- **"Block the gateway's admin UI" must cover the WAN address too.** A rule listing only the internal gateway IPs still let IoT reach the login page via the public IP (hairpin). Testing caught it, and the fix was "any gateway address".
- **Moving a network out of a zone silently orphans rules** whose source was that network in the old zone. Re-check every rule that references the moved network.
- **Check the DHCP-provided DNS server before isolating a network.** Guest clients were handed an internal DNS server the new zone could no longer reach. One explicit DNS allow fixed it.
- **Test clients need fixed MACs and out-of-pool addresses,** or the controller raises IP-conflict alerts.
