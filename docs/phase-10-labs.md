# Phase 10: Practice labs (first version live)

**Goal:** CCNA and cyber practice that launches from a browser, sits on an isolated VLAN, and puts the lesson next to the lab.

## What was built
- **One lab container** on the lab hypervisor, cloned from the same golden template as every other service.
- **Two network legs:**
  - the isolated Lab VLAN, for the lab's own internet egress
  - a portal-only leg, serving the web UI to the trusted network
  - policy routing keeps the portal's replies on its own interface
- **Portal:** nginx with a login. Each lesson page shows instructions on the left and live browser terminals on the right (shellinabox, bound to localhost).
- **CCNA-1, static routes and OSPF:** three FRRouting routers (IOS-style CLI) in a line with a host at each end. Students route it statically, then replace that with OSPF, then break and fix adjacencies (area, timers, passive interfaces).
- **Cyber-1, recon and web attacks:** a Kali container against DVWA and OWASP Juice Shop on a network with no internet. Covers discovery, service enumeration, manual SQL injection, sqlmap, and report-style write-ups.
- **`labctl reset <lab>`** returns a lab to its starting state.

## Isolation design (tested)
- Lab containers may never reach any private range. That's enforced in the `DOCKER-USER` chain, which Docker leaves for user rules.
- Only the attack box has internet, through a dedicated egress network. Routers, hosts and targets have none.
- Nothing arriving on the lab host's own uplinks can open a connection into the lab.
- Verified by probing DNS, hypervisor UI, media server, management VM and gateway from the attack box (all blocked), plus internet egress (allowed).

## Lessons learned
- **Docker "internal" networks drop routed traffic** (packets whose source is not on that network). Fine for targets, fatal for a routing lab. The router links use plain bridges plus explicit egress rules instead.
- **Docker 28+ drops packets addressed to a container that arrive from a different bridge** (raw-table "direct access" protection). A multi-router lab needs `allow-direct-routing`. The protection is then rebuilt explicitly, scoped to the lab host's uplinks.
- **An iptables rule with two `-s` or two `-d` flags is rejected.** A shell script without `set -e` skips it silently. The isolation script now fails loudly, and the test caught the gap first.
- **Pin package mirrors in lab images.** A distribution's redirector handed out a dead mirror mid-build.
