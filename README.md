# Homelab Infrastructure Overhaul

A personal homelab project: rebuilding a working-but-ad-hoc home lab into a segmented, hardened, monitored and backed-up environment, run as a phased project with approval gates, a risk register and measured before/after results.

![NetOps: the homelab operations dashboard (live topology, security posture, device inventory, change log)](docs/images/netops-dashboard.png)

*NetOps, the operations dashboard built in this project: a nightly agent scans every VLAN and redraws the map; posture is scored from the findings register. Sensitive details are blurred.*

> All identifiers in this repo (IP addresses, hostnames, domains, usernames, MAC addresses) are sanitized or replaced with examples. Dashboard screenshots blur IPs, MACs, domains and personal devices; generic server role names are left readable. Configuration shown here is illustrative; the real configs live in a private repository.

## The starting point (Phase 0 - discovery)

A read-only audit (network scans, hypervisor API with an auditor-only role, NAS and network controller APIs) found:

- **4 standalone Proxmox VE hypervisors**, with every running service on one of them; two hosts sat idle.
- **2 NAS units:** an older 4-disk RAID6 NAS holding ~13 TB with no snapshots or second copy, and a new Unraid server not yet in service.
- **7 network segments, but one firewall zone** with allow-all between them. Guest Wi-Fi could reach the hypervisor management interfaces.
- **Password SSH on 10 of 10 servers**, and hypervisors administered only through the shared root account with no MFA.
- **No hypervisor backup jobs** at all.
- Admin and application UIs served over plain HTTP on the LAN.
- Good news: **zero ports forwarded** from the internet, DNS egress already restricted, IoT isolated, and an IDS honeypot enabled.

| Baseline metric | Before |
|---|---|
| Firewall zones enforcing least privilege | 1 (allow-all) |
| Servers allowing password SSH | 10 / 10 |
| Services behind SSO | 0 |
| Systems with tested backups | 0 |
| Hosts reporting to a SIEM | 0 |
| Open high-severity findings | 4 |
| Ports exposed to the internet | 0 |

## The plan

| Phase | Focus | Status |
|---|---|---|
| 0 | Discovery and baseline (read-only) | done |
| 1 | Target architecture: zones, firewall matrix, placement, rollback plans | done |
| 2 | Backups (Proxmox Backup Server, 3-2-1) and NAS migration with checksum verification | in progress ([write-up](docs/phase-02-backups.md)) |
| 3 | Zone-based firewall, default-deny between VLANs, Wi-Fi hardening | in progress ([write-up](docs/phase-03-network.md)) |
| 4 | Central SSO (Authentik): OIDC, LDAP, forward-auth, MFA | planned |
| 5 | DNS ×2 | Done: primary + secondary with zone transfer |
| 6 | Hardening: named admins, key-only SSH, Ansible, CIS/STIG-style scans | in progress (baseline scan done) |
| 7 | SIEM (Wazuh): agents, syslog, alerting | planned |
| 8 | Remote access over Tailscale with per-user ACLs | planned |
| 9 | Self-hosted services for family and friends | planned |
| 10 | Labs | CCNP ENCOR labs on EVE-NG + cyber range |
| 11 | Dashboard and request/ticketing system | planned |

## How the work is run

- **Phase gates:** nothing changes until the design for that phase is approved.
- **Every change** has a backup, a test, a rollback step and a change record.
- **Everything as code** (Ansible, compose files) in a private repo; secrets encrypted or excluded.
- **Secret scanning** (gitleaks) and an identifier denylist run before every push to this public repo.

## Skills and standards applied

Network segmentation and zone-based firewalling, least privilege (NIST AC-6), boundary protection (SC-7), identification and MFA (IA-2), backup and recovery (CP-9), CIS/STIG-style hardening, SIEM operations, infrastructure as code, and risk-managed change control.

*Write-ups for each phase are added to [`docs/`](docs/) as phases complete.*
