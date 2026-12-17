# Phase 10b: From CCNA to CCNP, with EVE-NG as the lab engine

I passed the CCNA, so the lab moved up to **CCNP Enterprise (ENCOR 350-401)**.

## What changed
- **The old CCNA lab is retired.** It was three FRRouting containers in a line with a PC on each end. That was fine for static routes and OSPF, but containers can't do Layer 2 (STP, EtherChannel), EIGRP, or vendor-specific features.
- **EVE-NG is the new lab engine.** It runs as a nested-virtualization VM on a Proxmox node, so any vendor's image can join a topology: Cisco IOL and Catalyst 8000v first, and Arista, Juniper and others later.
- **Nine ENCOR labs,** each with a written guide (tasks, verification commands, "break it on purpose" exercises) and a ready-made EVE topology:
  1. Layer 2: VLANs, trunks, RSTP/MST, LACP
  2. OSPFv2/v3 multi-area, stub and NSSA, summarization
  3. EIGRP named mode vs OSPF
  4. BGP: eBGP/iBGP and path selection (weight, local-pref, AS-path)
  5. HSRP/VRRP with tracking, NAT, authenticated NTP
  6. VRF-lite, GRE, IPsec (the building blocks of DMVPN)
  7. Assurance: conditional debugs, IP SLA, SPAN/RSPAN, NetFlow
  8. Security: AAA, ACLs, CoPP, port security, DHCP snooping, DAI
  9. Automation: EEM, NETCONF/RESTCONF, Python
- **One source for both.** A small Python script generates the guide pages and the EVE topology files from the same data, so they can't drift apart.
- **The cyber range stays.** Kali against deliberately vulnerable web apps, still firewalled off from everything else.

## Security choices
- **I didn't run the vendor's convenience install script as-is.** It enables root SSH login and sets a known root password. I did the same steps by hand instead: the repo and signing key over HTTPS, then the package install. SSH stays key-only.
- **No default logins.** The default web login was replaced with a random password kept in the secrets store.
- **Lab traffic stays contained.** Lab devices reach the internet only through the isolated Lab VLAN; the home network is blocked by zone firewall rules.
- **Licensed images only.** Images come from legitimate free sources (Cisco Modeling Labs Free, vendor lab editions), never from "image packs".
