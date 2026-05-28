# Linux Hardening Practices (Ubuntu)

## Securing Linux System Network

This reference focuses on Linux network hardening for Ubuntu systems. The objective is to reduce attack surface, secure communications, control traffic flow, and improve visibility into network activity.

---

# 1) Introduction to Firewall

A firewall filters inbound and outbound traffic according to defined security policies. It is one of the first controls used to reduce network exposure.

### Core firewall concepts

| Concept            | Description                                |
| ------------------ | ------------------------------------------ |
| Inbound traffic    | Connections entering the host              |
| Outbound traffic   | Connections leaving the host               |
| Stateful filtering | Tracks established connections             |
| Default deny       | Block everything unless explicitly allowed |

Basic Ubuntu firewall management:

```bash
sudo ufw status verbose
sudo ufw enable
```

### Hardening notes

* Prefer default deny policies.
* Allow only required ports.
* Restrict management services by source IP.
* Audit firewall rules regularly.

---

# 2) iptables (tables, chains and targets)

`iptables` is the classic Linux packet filtering framework.

## Tables

| Table    | Purpose                        |
| -------- | ------------------------------ |
| `filter` | Packet filtering               |
| `nat`    | Network address translation    |
| `mangle` | Packet modification            |
| `raw`    | Connection tracking exceptions |

## Chains

| Chain     | Description      |
| --------- | ---------------- |
| `INPUT`   | Incoming packets |
| `OUTPUT`  | Outgoing packets |
| `FORWARD` | Routed traffic   |

## Targets

| Target   | Action               |
| -------- | -------------------- |
| `ACCEPT` | Allow traffic        |
| `DROP`   | Silently discard     |
| `REJECT` | Reject with response |
| `LOG`    | Log packet activity  |

View current rules:

```bash
sudo iptables -L -n -v
```

### Hardening notes

* Prefer explicit rules over permissive defaults.
* Log denied traffic carefully to avoid log flooding.
* Document rule intent and ownership.

---

# 3) iptables (practical examples)

## Default deny inbound policy

```bash
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

## Allow established traffic

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

## Allow SSH

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

## Allow loopback traffic

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
```

## Block specific IP

```bash
sudo iptables -A INPUT -s 192.168.1.50 -j DROP
```

## Save rules

```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

### Hardening notes

* Always allow loopback traffic.
* Avoid locking yourself out remotely.
* Use connection tracking for stateful filtering.

---

# 4) Firewall (`firewalld`)

`firewalld` is a dynamic firewall manager that simplifies firewall administration through zones and services.

Install firewalld:

```bash
sudo apt install firewalld
sudo systemctl enable firewalld
```

Check status:

```bash
sudo firewall-cmd --state
```
```bash
sudo firewall-cmd --list-all
```
```bash
sudo firewall-cmd --get-services
```

## Zones

Zones define trust levels for interfaces and traffic.

| Zone       | Typical usage            |
| ---------- | ------------------------ |
| `public`   | Untrusted networks       |
| `internal` | Trusted internal systems |
| `dmz`      | Public-facing systems    |
| `drop`     | Drop all traffic         |

List zones:

```bash
sudo firewall-cmd --get-zones
```
```bash
sudo firewall-cmd --get-active-zones
```

### Hardening notes

* Assign interfaces carefully.
* Use restrictive zones by default.
* Keep rules minimal and documented.

---

# 5) firewalld (Practical Examples)

## Allow SSH permanently

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

## Open custom port

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

## Remove service

```bash
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

## View active rules

```bash
sudo firewall-cmd --list-all
```

## Restrict source IP

```bash
sudo firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="10.0.0.5" service name="ssh" accept'
```

### Hardening notes

* Prefer services over raw ports when available.
* Use rich rules for granular restrictions.
* Audit permanent rules regularly.

---

# 6) firewalld (GUI)

`firewall-config` provides a graphical interface for managing `firewalld`.

Install GUI tool:

```bash
sudo apt install firewall-config
```

Launch GUI:

```bash
firewall-config
```

### Hardening notes

* Prefer CLI and Infrastructure-as-Code in production.
* GUI tools are useful for audits and learning.
* Ensure remote access rules are validated before applying.

---

# 7) Encrypt incoming and outgoing traffic

Encryption protects confidentiality and integrity during transmission.

## Common encrypted protocols

| Secure | Insecure replacement |
| ------ | -------------------- |
| SSH    | Telnet               |
| HTTPS  | HTTP                 |
| SFTP   | FTP                  |
| SMTPS  | SMTP                 |

## Generate TLS certificate

```bash
openssl req -x509 -newkey rsa:4096 \
  -keyout key.pem -out cert.pem -days 365 -nodes
```

## Test TLS endpoint

```bash
openssl s_client -connect example.com:443
```

### Hardening notes

* Disable weak ciphers and protocols.
* Enforce TLS 1.2+ or TLS 1.3.
* Use internal PKI or trusted CA chains.
* Encrypt east-west traffic where appropriate.

---

# 8) SSH vs. Telnet

Telnet transmits credentials in plaintext, while SSH encrypts traffic and supports modern authentication mechanisms.

| Feature               | SSH      | Telnet |
| --------------------- | -------- | ------ |
| Encryption            | Yes      | No     |
| Secure authentication | Yes      | No     |
| File transfer         | SFTP/SCP | No     |
| Integrity protection  | Yes      | No     |

Install SSH server:

```bash
sudo apt install openssh-server
```

Disable Telnet service:

```bash
sudo systemctl disable telnet.socket
sudo systemctl stop telnet.socket
```

### Hardening notes

* Use key-based authentication.
* Disable root SSH login.
* Restrict SSH access by IP.
* Remove Telnet entirely.

---

# 9) Turn off IPv6 (if not in use)

Disable IPv6 only if the environment truly does not require it. Leaving unmanaged IPv6 enabled may bypass IPv4-only firewall assumptions.

Temporary disable:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
```

Persistent configuration:

```bash
sudoedit /etc/sysctl.conf
# net.ipv6.conf.all.disable_ipv6 = 1
# net.ipv6.conf.default.disable_ipv6 = 1
```

Apply changes:

```bash
sudo sysctl -p
```

### Hardening notes

* Prefer securing IPv6 properly instead of disabling blindly.
* Validate cloud and orchestration dependencies.
* Ensure firewall policies cover both IPv4 and IPv6.

---

# Additional Linux Network Hardening Practices

# 10) Harden SSH configuration

SSH is usually the most exposed administrative service.

Recommended SSH hardening:

```bash
sudoedit /etc/ssh/sshd_config
# PermitRootLogin no
# PasswordAuthentication no
# MaxAuthTries 3
# AllowUsers devopsadmin
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

# 11) Use Fail2Ban for brute-force protection

Fail2Ban dynamically blocks abusive authentication attempts.

Install Fail2Ban:

```bash
sudo apt install fail2ban
```

Check jail status:

```bash
sudo fail2ban-client status sshd
```

### Hardening notes

* Tune ban thresholds carefully.
* Combine with MFA and SSH keys.
* Monitor false positives.

---

# 12) Disable unused network services

Every listening service expands the attack surface.

List listening sockets:

```bash
ss -tulpn
```

Disable service:

```bash
sudo systemctl disable avahi-daemon
sudo systemctl stop avahi-daemon
```

---

# 13) Harden kernel network parameters (`sysctl`)

Kernel networking parameters help mitigate spoofing and malformed traffic attacks.

Example settings:

```bash
sudoedit /etc/sysctl.conf
# net.ipv4.icmp_echo_ignore_broadcasts = 1
# net.ipv4.conf.all.accept_source_route = 0
# net.ipv4.conf.all.rp_filter = 1
# net.ipv4.tcp_syncookies = 1
```

Apply settings:

```bash
sudo sysctl -p
```

---

# 14) Restrict outbound traffic

Outbound filtering limits malware communication and unauthorized exfiltration.

Example:

```bash
sudo iptables -A OUTPUT -p tcp --dport 25 -j REJECT
```

### Hardening notes

* Especially valuable on servers.
* Monitor egress anomalies.
* Whitelist critical destinations where practical.

---

# 15) Use VPNs for administrative access

Administrative services should ideally be reachable only through VPN or bastion infrastructure.

Example WireGuard package:

```bash
sudo apt install wireguard
```

### Hardening notes

* Avoid exposing management interfaces publicly.
* Combine VPN access with MFA.
* Rotate VPN credentials regularly.

---

# 16) Monitor network activity

Network visibility helps identify scanning, abuse, and compromise.

Useful tools:

```bash
sudo apt install tcpdump nmap iftop
```

Capture packets:

```bash
sudo tcpdump -i eth0 port 22
```

Monitor connections:

```bash
iftop
```

---

# 17) Implement IDS/IPS solutions

Intrusion Detection and Prevention Systems monitor suspicious traffic patterns.

Common tools:

* Suricata
* Snort
* Zeek

Example:

```bash
sudo apt install suricata
sudo systemctl enable suricata
```

---

# Quick Linux Network Hardening Checklist

* Use default deny firewall policies
* Restrict inbound and outbound traffic
* Harden SSH aggressively
* Disable insecure protocols like Telnet
* Encrypt traffic with TLS and VPNs
* Disable unused services and ports
* Monitor network activity continuously
* Use Fail2Ban or equivalent protections
* Harden kernel networking parameters
* Apply IPv6 policy intentionally
* Restrict administrative access paths
