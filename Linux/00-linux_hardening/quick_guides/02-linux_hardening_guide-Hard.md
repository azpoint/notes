# Ubuntu VPS Hardening Quick Guide - Hard

This reference consolidates practical Linux hardening controls for Ubuntu VPS deployments used for:

* Web applications
* CI/CD environments
* NGINX reverse proxies
* Docker workloads
* Kubernetes or container orchestration

The guides are divided into three operational hardening levels:

| Level  | Goal                                                     |
| ------ | -------------------------------------------------------- |
| Base   | Reffer to Base File (~80%)      |
| Medium | Reffer to Medium File |
| Hard   | High-security posture with layered controls (~99%)       |

The focus is realistic implementation for a single operator with developer, DevOps, and sysadmin responsibilities.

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
