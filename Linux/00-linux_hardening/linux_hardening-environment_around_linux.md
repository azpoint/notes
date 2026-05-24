# Linux Hardening Practices (Ubuntu)

## Securing Environment Around Linux

This reference focuses on security controls surrounding Linux infrastructure rather than the operating system itself. The objective is to reduce exposure through network segmentation, encrypted communication, perimeter filtering, and secure application architecture.

---

# 1) Hardware / Network Firewall

Hardware firewalls and network firewalls filter traffic before it reaches Linux hosts. They provide perimeter-level traffic control, segmentation, and inspection.

## Common firewall functions

| Function            | Description                       |
| ------------------- | --------------------------------- |
| Packet filtering    | Allow or block traffic            |
| Stateful inspection | Track active sessions             |
| NAT                 | Hide internal addresses           |
| IDS/IPS             | Detect or block malicious traffic |
| VPN gateway         | Secure remote connectivity        |

## Example network segmentation

```text
Internet
   |
[Firewall]
   |
DMZ ---> Reverse Proxy ---> Internal Services
```

## Basic Linux firewall verification

```bash
ss -tulpn
sudo ufw status verbose
```

### Hardening notes

* Use default deny policies.
* Restrict management interfaces.
* Segment environments (prod/dev/staging).
* Limit east-west traffic between systems.
* Audit firewall rules periodically.

---

# 2) Network Address Translation (NAT)

NAT hides internal IP addresses behind a public gateway address. It reduces direct exposure of internal systems and simplifies address management.

## Types of NAT

| Type | Description              |
| ---- | ------------------------ |
| SNAT | Source NAT               |
| DNAT | Destination NAT          |
| PAT  | Port Address Translation |

## Enable IP forwarding

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persist configuration:

```bash
sudoedit /etc/sysctl.conf
# net.ipv4.ip_forward = 1
```

## Example NAT with iptables

```bash
sudo iptables -t nat -A POSTROUTING \
  -o eth0 -j MASQUERADE
```

View NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

### Hardening notes

* NAT is not a firewall by itself.
* Restrict forwarded traffic explicitly.
* Monitor exposed ports carefully.
* Avoid unnecessary port forwarding.

---

# 3) VPN Tunnel

VPNs encrypt traffic between endpoints across untrusted networks. They are commonly used for remote administration, site-to-site connectivity, and secure access.

## Common VPN technologies

| VPN       | Notes                  |
| --------- | ---------------------- |
| WireGuard | Lightweight and modern |
| OpenVPN   | Mature and flexible    |
| IPsec     | Enterprise standard    |

## Install WireGuard

```bash
sudo apt install wireguard
```

## Generate keys

```bash
wg genkey | tee privatekey | wg pubkey > publickey
```

## Bring up VPN interface

```bash
sudo wg-quick up wg0
```

Check VPN status:

```bash
sudo wg show
```

### Hardening notes

* Prefer VPN-only administrative access.
* Combine VPN access with MFA.
* Rotate keys periodically.
* Restrict VPN client routes.
* Monitor active VPN sessions.

---

# 4) Application and Database Encryption

Applications and databases should encrypt sensitive data both in transit and at rest.

## Encryption categories

| Type                         | Purpose                  |
| ---------------------------- | ------------------------ |
| TLS                          | Encrypt network traffic  |
| Full disk encryption         | Protect storage devices  |
| Database encryption          | Protect stored records   |
| Application-layer encryption | Encrypt sensitive fields |

---

## TLS for applications

Generate self-signed certificate:

```bash
openssl req -x509 -newkey rsa:4096 \
  -keyout key.pem -out cert.pem -days 365 -nodes
```

Test HTTPS endpoint:

```bash
openssl s_client -connect example.com:443
```

### Hardening notes

* Enforce TLS 1.2+ or TLS 1.3.
* Disable weak ciphers.
* Use HSTS where appropriate.
* Rotate certificates before expiration.

---

## Database encryption examples

### MySQL / MariaDB TLS

```bash
mysql --ssl-mode=REQUIRED -u appuser -p
```

### PostgreSQL TLS verification

```bash
psql "sslmode=require host=db.internal"
```

### Hardening notes

* Never expose databases directly to the internet.
* Restrict database listeners.
* Use encrypted backups.
* Separate application and database tiers.

---

## Secrets management

Applications should never store plaintext secrets in repositories or environment sprawl.

### Common tools

* HashiCorp Vault
* AWS Secrets Manager
* Azure Key Vault
* GCP Secret Manager
* SOPS + KMS

### Example environment variable usage

```bash
export DB_PASSWORD='supersecret'
```

### Hardening notes

* Avoid hardcoded credentials.
* Rotate secrets automatically.
* Limit secret scope and lifetime.
* Audit secret access.

---

# Additional Environment Hardening Practices

# 5) Network segmentation

Separate workloads based on trust boundaries and operational roles.

## Common segments

* DMZ
* Production
* Development
* Management
* Backup network

Example VLAN inspection:

```bash
ip link
bridge vlan show
```

### Hardening notes

* Restrict lateral movement.
* Separate admin traffic from application traffic.
* Isolate sensitive workloads.

---

# 6) Reverse proxies and load balancers

Reverse proxies reduce direct exposure of backend services and centralize TLS handling.

## Common tools

* NGINX
* HAProxy
* Traefik
* Envoy

Check listening services:

```bash
ss -tulpn
```

### Hardening notes

* Terminate TLS centrally.
* Enable rate limiting.
* Hide backend topology.
* Use WAF capabilities where needed.

---

# 7) Web Application Firewall (WAF)

WAFs inspect HTTP traffic and help mitigate application-layer attacks.

## Common WAF solutions

* ModSecurity
* Cloudflare WAF
* AWS WAF
* NGINX App Protect

### Example ModSecurity install

```bash
sudo apt install libapache2-mod-security2
```

### Hardening notes

* Tune rules to reduce false positives.
* Monitor blocked requests.
* Combine WAF with secure application development.

---

# 8) IDS/IPS systems

Intrusion Detection and Prevention Systems analyze network traffic for suspicious activity.

## Common tools

* Suricata
* Snort
* Zeek

Example installation:

```bash
sudo apt install suricata
sudo systemctl enable suricata
```

### Hardening notes

* Keep detection rules updated.
* Integrate alerts with SIEM tooling.
* Monitor encrypted traffic metadata carefully.

---

# 9) Centralized logging and SIEM integration

Centralized visibility improves incident detection and correlation.

## Common platforms

* ELK Stack
* OpenSearch
* Graylog
* Splunk
* Wazuh

Example rsyslog forwarding:

```bash
sudoedit /etc/rsyslog.conf
# *.* @@logserver.internal:514
```

Restart logging service:

```bash
sudo systemctl restart rsyslog
```

### Hardening notes

* Protect log integrity.
* Synchronize system time.
* Restrict access to security logs.

---

# 10) Bastion hosts and jump servers

Administrative access should pass through hardened entry points instead of exposing all systems directly.

Example SSH jump host:

```bash
ssh -J admin@bastion.internal admin@app.internal
```

### Hardening notes

* Enable MFA on bastion hosts.
* Record privileged sessions.
* Restrict source IP ranges.

---

# 11) Zero Trust networking concepts

Zero Trust assumes no implicit trust between systems or networks.

## Core principles

* Verify explicitly
* Least privilege
* Continuous validation
* Microsegmentation

### Operational examples

* Identity-aware proxies
* Device posture checks
* Short-lived credentials
* Service-to-service authentication

---

# 12) Secure backup infrastructure

Backup environments are high-value targets during ransomware attacks.

Example encrypted backup:

```bash
gpg -c backup.tar.gz
```

### Hardening notes

* Use immutable or offline backups.
* Isolate backup credentials.
* Test recovery procedures regularly.

---

# Quick Environment Hardening Checklist

* Use perimeter and host firewalls
* Segment networks aggressively
* Restrict exposed services
* Use VPNs for administrative access
* Encrypt traffic with TLS everywhere practical
* Protect secrets with centralized management
* Deploy WAF and IDS/IPS controls
* Centralize logging and monitoring
* Isolate backup infrastructure
* Use bastion hosts for privileged access
* Implement Zero Trust principles progressively
