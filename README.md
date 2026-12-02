# Segmented Network Firewall Lab

📄 **[Read the full project report (PDF)](segmented-network-firewall-report.pdf)**

I built a small four-zone company network on my M4 MacBook and protected it with a Linux firewall that I configured by hand with nftables. Then I tested it from three angles: as an employee, as an outside attacker, and as an attacker who has already taken over the web server.

**Stack:** VirtualBox · Ubuntu Server 26.04 (ARM64) · nftables · netplan · nginx · PostgreSQL 18 · Kali · nmap, tcpdump, arping, netcat

## The design

```
            [ Kali as internet attacker ]
                        |
              WAN  wan-net 10.0.99.0/24
                        |
          [ fw-router: Ubuntu + nftables ]   WAN 10.0.99.250
           /            |             \
      LAN               DMZ              DB zone
  10.10.10.0/24    172.16.1.0/24     10.20.20.0/24
  admin laptop     web-dmz (nginx)    db-server (PostgreSQL)
  .50              .10                .5
```

The zones are VirtualBox internal networks, so the only path between them goes through the router. OPNsense doesn't run on Apple Silicon, so I used an Ubuntu server with four network cards, IP forwarding turned on, and nftables as the firewall.

**Business needs:**

1. Customers on the internet can reach the website.
2. The web app can use the database.
3. Employees can browse the web.
4. Only the IT admin can SSH into the servers.
5. Servers get patched.

**Policy:** default deny everywhere, and I opened only what those five needs require. The full ruleset is in [`configs/nftables.conf`](configs/nftables.conf).

| # | From → To | Port | Why |
|---|---|---|---|
| 1 | Internet → web (via DNAT) | 80, 443 | Public website |
| 2 | web → db only | 5432 | The app's only route to the database |
| 3 | LAN → internet | 80, 443 | Browsing |
| 4 | LAN → 1.1.1.1 only | 53 | DNS, limited to one resolver |
| 5 | LAN → web | 80, 443 | Same access customers get |
| 6 | admin `.50` → web, db | 22 | Management, from one IP only |
| 7 | admin `.50` → web, db | ping | Troubleshooting |

**Deliberately blocked:** servers have no internet access at all. I picked a maintenance-window model over always-on egress, so a compromised server can't download tools or call home. When a server needs updates, I open a temporary rule, patch, and reload the config to close it.

A few decisions I'd point out in an interview:

- **Firewall before forwarding.** The ruleset loads at early boot, and I enabled `ip_forward` only after default deny was live. If a change gets interrupted halfway, the network fails closed.
- **SSH is tied to both interface and IP.** A spoofed `10.10.10.50` arriving from the DMZ won't match the rule.
- **Defense in depth on the database.** The firewall allows only the web server on 5432, and `pg_hba.conf` independently allows only `172.16.1.10`. The app uses a dedicated `webapp` account, not the superuser.
- **Allow rules sit above the log rule,** so the drop log only shows traffic that was actually blocked.

## Testing

I predicted every result before running it, then confirmed it with firewall logs.

**Baseline, before any allow rules.** Everything between zones was blocked, and only the router's own management worked. (`01`, `02`, `04`, `05`)

**After the rules:**

| ID | Test | Result |
|---|---|---|
| T2 | web → db ping | ❌ blocked (only 5432 was opened) |
| T3 | web → internet | ❌ blocked at DNS (no server egress) |
| T6–T8 | admin → web: ping, HTTP, SSH | ✅ (`08`) |
| T9 | laptop → internet HTTP | ✅ DNS + NAT working (`09`) |
| T10 | laptop → db 5432 | ❌ timed out, blocked by the firewall |
| T11 | laptop → internet ping | ❌ no ICMP egress |
| T12 | web → db 5432 | ✅ succeeded (`16`) |
| T13 | web → db SSH | ❌ blocked |

T12 was the most useful test. Its result changed three times, and each result pointed at a different layer:

1. **Timed out:** dropped by the firewall.
2. **Connection refused:** the firewall let it through, but PostgreSQL was only listening on localhost.
3. **Succeeded:** after I set `listen_addresses` and `pg_hba.conf`.

**Outside attacker (Kali on the WAN):**

| ID | Test | Result |
|---|---|---|
| T14 | `curl` the public IP | ✅ `web-dmz is alive`, served through port forwarding |
| T15 | reach `172.16.1.10` directly | ❌ not routable from outside |
| T16 | SSH to the firewall | ❌ timed out |
| T17 | `nmap -p 22,80,443` | 22 filtered · 80 open · 443 closed (`23`) |

An outsider sees one web page and nothing else.

**Compromised web server.** I SSHed into web-dmz and acted as an intruder (`24`, `25`):

- Scanned the database on ports 22, 80, 443, 3306, and 5432. **Only 5432 answered.**
- Tried to reach the admin laptop, SSH to the firewall, download tools, and call home on 443. **All of it was dropped.**
- On the router, the drop log showed every move from `SRC=172.16.1.10`, which is what a SOC analyst would see (`26`, `27`).

## Things that broke, and how I fixed them

- **The WAN was on the wrong network.** The installer showed `192.168.1.7` instead of a `10.0.99.x` address. I traced it to the adapter being attached to the wrong NAT network.
- **I nearly renamed an existing VirtualBox network** instead of creating a new one. Since then I check which object is selected before I click Apply.
- **An IP conflict on the WAN.** T17 showed every port filtered even though `curl` worked, and nmap reported a MAC address that wasn't my router's. `arping` showed **two devices answering for 10.0.99.3**: my router and a VirtualBox NAT service (`20`). I moved the WAN to a static `10.0.99.250`, and `arping` then got a single answer (`22`). None of the firewall rules needed changing, because they match interface names, not IPs. A tcpdump capture of the DNAT flow (`19`) confirmed the NAT path was fine. That capture also helped me correct my first guess, which was that the web server had simply been offline.
- **Clock drift broke apt and HTTPS.** The VMs' clocks froze while my Mac slept, so apt rejected package lists as "not valid yet" and curl rejected certificates. This is a side effect of no-egress servers: they can't reach NTP either.
- **db-server was missing OpenSSH.** That was my first real maintenance window: open a temporary rule, install and patch, reload the config, and verify the rule is gone (`10`–`12`).

## Phase 9: Splunk monitoring

I forwarded the firewall's blocked-traffic logs with rsyslog over TCP port 1514 to Splunk, running in Docker on my Mac. Splunk Enterprise doesn't support ARM, so it runs through Rosetta. The rsyslog rule only forwards firewall drop lines, with a disk queue so logs aren't lost if Splunk is down.

I built a "Firewall Monitoring" dashboard with three panels:

- **Attack targets,** with DNS noise filtered out.
- **Blocked traffic over time.**
- **Possible compromise,** a table that shows the hacked web server making 18 attempts against 4 hosts on 4 ports.

![Firewall Monitoring dashboard in Splunk](screenshots/28-splunk-dashboard.png)

Two problems I ran into:

- **Clock drift.** The router's clock drifted while my Mac slept, which put events hours in the past. I fixed it with chrony's `makestep 1 -1`.
- **DNS noise.** Background DNS noise used up the 10-per-minute log limit, which hid some attack attempts.

The full write-up is in the [PDF report](segmented-network-firewall-report.pdf).

## What I'd improve next

- Drop known DNS noise from servers without logging it. The 10/min log limit was getting used up by background DNS retries, so some of the attacker's scan attempts went unlogged.
- Make the router an internal NTP server.
- Forward only port 80 until HTTPS is set up. Right now 443 shows `closed`, which tells an attacker a host is behind it.
- Remove the WAN DHCP rule, which isn't needed now that the WAN is static.
- Switch to key-only SSH.
- Turn the "possible compromise" search into an automatic Splunk alert.
- Put Splunk on its own management zone and only accept logs from the firewall.

## Repo layout

- `configs/`: nftables ruleset, netplan files, sysctl setting, PostgreSQL changes
- `screenshots/`: numbered evidence, referenced above as `01`–`28`
