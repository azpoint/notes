# Ubuntu VPS Hardening Quick Guides - Medium

This reference consolidates practical Linux hardening controls for Ubuntu VPS deployments used for:

* Web applications
* CI/CD environments
* NGINX reverse proxies
* Docker workloads
* Kubernetes or container orchestration

The guides are divided into three operational hardening levels:

| Level  | Goal                                                     |
| ------ | -------------------------------------------------------- |
| Base   | Reffer to Base File      |
| Medium | Covers most realistic operational attack paths (~90–95%) |
| Hard   | Reffer to Hard File       |

The focus is realistic implementation for a single operator with developer, DevOps, and sysadmin responsibilities.

---

# MEDIUM HARDENING GUIDE

> Goal: Strong production-grade security posture.

Estimated implementation time:

* 2–6 hours

Recommended for:

* Internet-facing production workloads
* Small SaaS deployments
* CI/CD runners
* Kubernetes nodes

Includes everything from BASE plus the following.

---

# 1) Harden filesystem mounts

Edit `/etc/fstab`:

```text
tmpfs /tmp tmpfs defaults,noexec,nosuid,nodev 0 0
```

Remount:

```bash
sudo mount -o remount /tmp
```

---

# 2) Enable AppArmor

Ubuntu already ships with AppArmor.

Check status:

```bash
sudo aa-status
```

Enforce profiles:

```bash
sudo aa-enforce /etc/apparmor.d/*
```

---

# 3) Harden sysctl network settings

```bash
sudoedit /etc/sysctl.conf
```

Recommended baseline:

```text
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
```

Apply:

```bash
sudo sysctl -p
```

---

# 4) Lock down cronjobs

```bash
sudoedit /etc/cron.allow
sudo chmod 600 /etc/crontab
```

Audit scheduled tasks:

```bash
crontab -l
ls -la /etc/cron*
```

---

# 5) Install auditd

```bash
sudo apt install auditd -y
sudo systemctl enable auditd
```

Monitor passwd changes:

```bash
sudo auditctl -w /etc/passwd -p wa
```

---

# 6) Separate partitions

Recommended mounts:

* `/tmp`
* `/var/log`
* `/home`

Useful for:

* preventing disk exhaustion
* mount hardening
* log isolation

---

# 7) Harden Docker and containers

Run containers as non-root:

```dockerfile
USER 1000
```

Drop capabilities:

```bash
docker run --cap-drop ALL
```

Prevent privileged containers:

```bash
--privileged
```

Avoid using it unless absolutely necessary.

---

# 8) Kubernetes security baseline

Recommendations:

* Disable anonymous API access
* Use RBAC
* Restrict kubeconfig permissions
* Enable NetworkPolicies
* Use namespaces aggressively

Example:

```bash
kubectl auth can-i --list
```

---

# 9) Centralized logging

Install rsyslog forwarding or log shipping.

Example:

```bash
sudoedit /etc/rsyslog.conf
# *.* @@logserver.internal:514
```

---

# 10) Restrict outbound traffic

Example:

```bash
sudo ufw default deny outgoing
sudo ufw allow out 53
sudo ufw allow out 443
```

Useful for:

* malware containment
* reducing exfiltration
* CI/CD isolation

---

# 11) Secure backups

Use encrypted backups:

```bash
gpg -c backup.tar.gz
```

Test restores regularly.

---

# MEDIUM CHECKLIST

* [ ] BASE guide completed
* [ ] Hardened mount options enabled
* [ ] AppArmor enforcing profiles
* [ ] sysctl network hardening applied
* [ ] Cronjobs restricted and audited
* [ ] auditd installed
* [ ] Critical partitions separated
* [ ] Containers running as non-root
* [ ] Privileged containers avoided
* [ ] Kubernetes RBAC enabled
* [ ] Centralized logging configured
* [ ] Outbound traffic restricted
* [ ] Encrypted backups configured

---

---

# HARD HARDENING GUIDE

> Goal: High-security operational posture with layered defense.

Estimated implementation time:

* 1–3 days

Recommended for:

* Sensitive infrastructure
* Public SaaS platforms
* Multi-tenant systems
* High-risk internet exposure

Includes everything from BASE and MEDIUM plus the following.

---

# 1) Full disk encryption

Use LUKS encryption.

```bash
sudo cryptsetup luksFormat /dev/sdb1
```

### Hardening notes

* Protect snapshots and backups.
* Encrypt secondary volumes.

---

# 2) Immutable critical files

Protect critical configs:

```bash
sudo chattr +i /etc/passwd
sudo chattr +i /etc/shadow
```

Inspect:

```bash
lsattr /etc/passwd
```

---

# 3) SELinux or advanced AppArmor confinement

Prefer mandatory access control enforcement.

Install SELinux:

```bash
sudo apt install selinux-basics selinux-policy-default
```

Enable:

```bash
sudo selinux-activate
```

---

# 4) VPN-only administrative access

Do not expose SSH publicly.

Install WireGuard:

```bash
sudo apt install wireguard
```

Administrative model:

```text
Internet -> VPN -> Bastion -> Internal Nodes
```

---

# 5) Bastion host architecture

Use dedicated jump hosts.

SSH through bastion:

```bash
ssh -J admin@bastion.internal admin@app.internal
```

---

# 6) IDS / IPS deployment

Install Suricata:

```bash
sudo apt install suricata
sudo systemctl enable suricata
```

---

# 7) File integrity monitoring

Install AIDE:

```bash
sudo apt install aide
sudo aideinit
```

Run checks:

```bash
sudo aide --check
```

---

# 8) Secrets management

Avoid local plaintext secrets.

Recommended:

* HashiCorp Vault
* SOPS + age
* AWS Secrets Manager
* GCP Secret Manager

Example SOPS workflow:

```bash
sops secrets.yaml
```

---

# 9) Rootless containers and sandboxing

Use:

* Rootless Docker
* gVisor
* Kata Containers
* seccomp profiles

Example:

```bash
docker run --security-opt=no-new-privileges
```

---

# 10) Disable unused kernel modules

Blacklist unnecessary modules:

```bash
echo 'blacklist usb-storage' | sudo tee /etc/modprobe.d/disable-usb.conf
```

---

# 11) Zero Trust networking principles

Recommendations:

* Mutual TLS
* Service identity validation
* Short-lived credentials
* Microsegmentation
* Least privilege networking

---

# 12) Continuous vulnerability scanning

Recommended tools:

* Trivy
* Grype
* Lynis
* OpenVAS
* kube-bench

Example:

```bash
trivy image nginx:latest
```

---

# 13) CI/CD pipeline hardening

Recommendations:

* Isolated runners
* Signed container images
* Secret scanning
* Branch protection
* Least privilege deploy tokens

Example:

```bash
cosign sign myimage:latest
```

---

# 14) Runtime threat detection

Recommended tools:

* Falco
* Tetragon
* Wazuh

Example:

```bash
sudo systemctl status falco
```

---

# 15) Immutable infrastructure mindset

Prefer:

* Terraform
* Ansible
* GitOps
* Kubernetes declarative configs

Avoid:

* manual production changes
* snowflake servers

---

# HARD CHECKLIST

* [ ] BASE guide completed
* [ ] MEDIUM guide completed
* [ ] Full disk encryption enabled
* [ ] Immutable critical files configured
* [ ] SELinux or advanced AppArmor enforced
* [ ] SSH hidden behind VPN/bastion
* [ ] IDS/IPS deployed
* [ ] File integrity monitoring enabled
* [ ] Centralized secrets management implemented
* [ ] Rootless containers configured
* [ ] Runtime security tooling installed
* [ ] Continuous vulnerability scanning enabled
* [ ] CI/CD pipeline hardened
* [ ] Zero Trust principles applied
* [ ] Infrastructure managed declaratively
