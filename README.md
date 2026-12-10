# H&M IPFire Firewall-Local

Release 1.9.0-ui 2026-12-10

A professional-grade modular firewall orchestration add-on for IPFire. Manages iptables/ipset rules via four Single Source of Truth (SST) master list files. Deployed as a Pakfire `.ipfire` package.

**[› Usage Guide with screenshots](USAGE.md)**

**[› Feature list explained](docs/FEATURE_LIST.md)**

---

> **Note — about this repository**
>
> This repository publishes **final package releases only**. The release assets
> (`.ipfire` + `.sha256`) attached to each GitHub release are everything you need to install
> the add-on via Pakfire.

---

## Requirements

- IPFire 2.x (tested on Core Update 185+, APU2D4 hardware)
- Pakfire package manager (bundled with IPFire)

---

## Installation

Install via utilities included in release assets:

```bash
# Download the latest release package from the Releases page, unpack it under /opt/pakfire/tmp then:
NAME=firewall-local bash update.sh   # or install.sh for a fresh install
```

See the [Usage Guide](USAGE.md) for full post-install configuration steps.

---

## What It Does

Firewall-local extends IPFire's native firewall with several independently manageable rule domains,
each backed by a plain-text master list file that the web UI reads and writes:

| Module | What it manages |
|--------|----------------|
| **ASN Block** | Drop or accept traffic by Autonomous System Number — blocks entire ISPs, hosting ranges, or cloud CDNs in one rule |
| **IP / CIDR Rules** | Fine-grained allow/deny rules by IP, subnet, protocol, and port — covers both inbound and forwarded traffic |
| **SMB Allow** | Selective SMB (Samba) forwarding exceptions — while DROPSAMBA is enforced for all the other machines |
| **Country Allowlist** | LOCATIONBLOCK whitelist — limits inbound access to a configured set of countries only (default is to block every inbound packet) |
| **Outgoing Location Block** | Blocks forwarded outbound traffic destined for specified countries (FORWARDFW + OUTGOINGFW) |
| **Company Block** | Blocks forwarded and outbound traffic to all IPv4 networks owned by named companies — resolved via `location search-as` → ASNs → CIDRs at firewall start |

All modules are applied idempotently on every `firewall.local reload` so no manual iptables
management is needed after a rule change or reboot.

---

## Installed Layout

After installation the add-on places files at these paths on the IPFire system:

```
/etc/sysconfig/
  firewall.local                  # Main orchestrator — IPFire calls this on start/stop/reload

/var/ipfire/fw.local/             # Add-on root (nobody:nobody 755)
  fw-local.settings               # Module enabled/disabled state (nobody:nobody 644)
  lists/                          # Master lists (nobody:nobody 644)
    asn_master.list               # ASN-based rules
    ip_master.list                # IP/CIDR-based rules
    smb_master.list               # SMB host rules
    locationallow_master.list     # Country whitelist (CC=on/off,DESC)
    company_master.list           # Company block (key=STATE,DESC)
  scripts/                        # Modular extension scripts (root:root 755)
    README                        # Naming convention and execution order
    *_start.sh                    # Sourced on firewall.local start and reload
    *_stop.sh                     # Sourced on firewall.local stop and reload

/usr/local/bin/
  firewall_functions              # Core function library (600 root:root)

/srv/web/ipfire/cgi-bin/
  firewall-local.cgi              # Module Dashboard
  location-allow.cgi              # Country Allowlist
  asn-block.cgi                   # ASN Rule Manager
  ip-rules.cgi                    # IP / CIDR Rule Manager
  smb-allow.cgi                   # SMB Exception Manager
  outgoing-location-block.cgi     # Outgoing Location Block
  company-block.cgi               # Company Block

/var/ipfire/menu.d/
  EX-firewall-local.menu          # IPFire web UI navigation entry
```

---

## Master List Formats

All list files live at `/var/ipfire/fw.local/lists/` and are read/written by both the web UI and the firewall engine. Lines starting with `#` and blank lines are always skipped.

| File | Format | Notes |
|------|--------|-------|
| `asn_master.list` | `ASN;TABLE;ACTION;DIR;LOG;CHAINS` | CHAINS is space-separated |
| `ip_master.list` | `OBJECT;TABLE;ACTION;DIR;PROTO;PORT;CHAINS` | PORT can be `80,443` for multiport |
| `smb_master.list` | `Host_Fragment;ACTION;IP_DEST` | Resolves via `/var/ipfire/fwhosts/customhosts` |
| `locationallow_master.list` | `CC=STATE,DESC` | `on` = active, `off` = disabled but preserved in UI |
| `company_master.list` | `key=STATE,DESC` | key passed to `location search-as`; letters/digits/spaces/hyphens only |

---

## Modular Scripts

Place custom iptables rules in `/var/ipfire/fw.local/scripts/` following the naming convention:

| File pattern | When sourced |
|---|---|
| `<name>_start.sh` | `firewall.local start` and `reload` — after all master lists are applied |
| `<name>_stop.sh` | `firewall.local stop` and `reload` — after all master lists are removed |

Scripts must be executable (`chmod 755`). They are sourced in alphabetical order within each phase. See `/var/ipfire/fw.local/scripts/README` on the installed system for details.

### Bundled script pairs

| Script pair | What it does |
|---|---|
| `CVE-2026-98432_DROP_ip-options` | Optional interim mitigation for CVE-2026-98432 until Core Update 205 is applied. Filters IPv4 packets that carry IP header options on INPUT and FORWARD. |
| `DNS_RETURN_port-53-tcp_ppp0` | Lets TCP/53 leave through `ppp0` ahead of the outgoing country policy, so a recursive resolver still reaches authoritative name servers. |
| `WG_log_w_WG-HANDSHAKE_level-4` | Logs new WireGuard handshake packets (UDP 1195, prefix `WG-HANDSHAKE:`) in `WGINPUT`. Skipped when WireGuard is not configured. |
| `WHOIS_RETURN_port-43_OUTGOINGFW` | Lets outbound WHOIS (TCP/43) through the country policy in `FORWARDFW` and `OUTGOINGFW`. |

### CVE-2026-98432 module settings

File: `/var/ipfire/fw.local/ip-options.settings`. It is read, never executed, and kept across updates.
Apply a change with `/etc/sysconfig/firewall.local reload`.

| Key | Values | Meaning |
|---|---|---|
| `ENABLED` | `on` / `off` | Turn the module on or off. A missing file means `off`. |
| `ACTION` | `log` / `drop` | `log` writes a rate-limited syslog line (`FL_IPOPTS-LOG:`) and drops nothing. `drop` logs and drops. Start with `log`. |
| `SCOPE` | `all` / `tcp` | `all` matches every IPv4 packet with IP options. This also affects IGMP, `ping -R` and CIPSO-labelled traffic. `tcp` matches TCP only. |

When the kernel exposes `net.mptcp.enabled`, the module sets it to `0` while active and restores the
previous value when it is stopped. To see how many packets matched:

```
iptables -L FL_IPOPTS -n -v
grep FL_IPOPTS /var/log/messages
```

If you run Suricata in IPS mode, packets it drops never reach this module, so the counter can stay at zero.

### What the module protects

The jump is the first rule of both `INPUT` and `FORWARD`, so the filter applies to

- packets addressed to the firewall itself (`INPUT`), and
- packets the firewall forwards to other machines (`FORWARD`), for example a server behind a
  port forward.

A server behind the firewall is therefore covered as well, in `ACTION=drop`, when all of these hold:

1. Traffic to the server crosses the firewall (a forward or port-forward rule exists). Traffic that
   does not cross it is not covered: machines on the same network segment, or a second path to the
   server such as Wi-Fi, another router or a VPN that bypasses the firewall.
2. The packets reach the firewall with their IP header options intact. Packets are normally forwarded
   with their options; a provider may already drop such packets before they reach you.
3. The module is enabled and `ACTION=drop`. In log mode nothing is dropped.

Notes:

- "IP options" are options in the IPv4 header (header length above 5 words). TCP options such as MSS or
  window scaling are a different thing and are never matched.
- The forwarded path follows from where the jump sits (one jump in each chain, checked on a test
  system). Traffic that is dropped on its way to a server has not been measured end to end yet.
- IPv4 only.
- The filter does not replace patching the servers behind the firewall (new kernel and a reboot). For a
  Linux server whose distribution has no fix yet, the vendor advisory names one interim step on the
  server itself: disable Multipath TCP (`net.mptcp.enabled=0`). The advisory says this reduces the
  conditions for running code but does not resolve the issue. The module sets that value on the
  firewall only, never on other machines.
- `SCOPE=all` also drops IGMP (Router Alert) and `ping -R` that cross the firewall. To protect
  servers only, `SCOPE=tcp` is usually enough.

---

## Runtime Behaviour

### Country ipset lifecycle

**Location Allow** — each active country (`CC=on`) gets its own kernel ipset named `allow_cc_XX`
(e.g. `allow_cc_DE`). All active sets are collected into a parent `allow_zone_master` (`list:set`)
that the LOCATIONBLOCK chain matches against.

**Outgoing Location Block** — each country in the Custom Location Group gets a `block_cc_XX` ipset.
All are collected into `GL_BAD_COUNTRIES` (`list:set`) matched against the destination address on
FORWARDFW and OUTGOINGFW (REJECT). Both functions load country networks from IPFire's pre-generated
`/var/lib/location/ipset/${CC}v4.ipset` files — reducing 230-country load time from ~32 minutes
to ~35 seconds on APU2D4 hardware.

When a country is removed and Apply is clicked, `firewall.local reload` runs a stop → start cycle:

| Phase | What happens |
|---|---|
| **Stop** | `allow_cc_XX` is flushed. Destroy may fail if the set is still referenced — the empty shell stays in kernel memory. |
| **Start** | `allow_zone_master` is rebuilt from the current CC list. The removed country is not re-added; its empty set drops to `References: 0`. |
| **Next stop** | With `References: 0`, `ipset destroy` succeeds and the orphan is removed. |

The DEBUG log message `Set allow_cc_XX is locked by kernel. Flushed and left active for safety.`
is normal when removing a country. The empty set holds no entries and has no iptables references —
it is removed automatically on the next reload or stop.

```bash
# Verify state after removing a country:
ipset list allow_cc_XX   # expect: Number of entries: 0, References: 0
```

---

## License

MIT — see [LICENSE](LICENSE).
