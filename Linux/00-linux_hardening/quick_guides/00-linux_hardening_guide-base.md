# Ubuntu VPS Hardening Quick Guide - Base

This reference consolidates practical Linux hardening controls for Ubuntu VPS deployments used for:

* Web applications
* CI/CD environments
* NGINX reverse proxies
* Docker workloads
* Kubernetes or container orchestration

The guides are divided into three operational hardening levels:

| Level  | Goal                                                     |
| ------ | -------------------------------------------------------- |
| Base   | Covers the majority of common attack vectors (~80%)      |
| Medium | Reffer to Medium File |
| Hard   | Reffer to Hard File       |

The focus is realistic implementation for a single operator with developer, DevOps, and sysadmin responsibilities.

---

# BASE HARDENING GUIDE

> Goal: Rapid deployment with strong baseline security.

Estimated implementation time:

* 30–90 minutes

Recommended for:

* Personal VPS
* Small production apps
* Side projects
* Internal tooling

---

# 1) Keep system updated

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install unattended-upgrades -y
```

Enable automatic security updates:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

---

# 2) Create non-root admin user

```bash
sudo adduser devops
sudo usermod -aG sudo devops
```

Disable direct root SSH login:

```bash
sudoedit /etc/ssh/sshd_config
# PermitRootLogin no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

# 3) Use SSH keys only

Disable password authentication:

```bash
sudoedit /etc/ssh/sshd_config
# PasswordAuthentication no
# PubkeyAuthentication yes
```

Generate SSH key:

```bash
ssh-keygen -t ed25519
```

---

# 4) Change SSH port

```bash
sudoedit /etc/ssh/sshd_config
# Port 2222
```

---

# 5) Install firewall

Using UFW:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

---

# 6) Install Fail2Ban

```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
```

Check status:

```bash
sudo fail2ban-client status sshd
```

---

# 7) Remove unnecessary packages

```bash
sudo apt autoremove -y
sudo apt autoclean
```

Inspect services:

```bash
ss -tulpn
systemctl list-units --type=service
```

---

# 8) Harden Docker basics

Avoid exposing Docker daemon publicly.

```bash
sudo systemctl status docker
```

Do NOT expose:

```text
tcp://0.0.0.0:2375
```

Use rootless Docker if practical:

```bash
dockerd-rootless-setuptool.sh install
```

---

# 9) Secure NGINX

Hide version:

```bash
sudoedit /etc/nginx/nginx.conf
# server_tokens off;
```

Enable HTTPS using Let's Encrypt:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```

---

# 10) Enable basic monitoring

```bash
sudo apt install htop iotop ncdu
```

Inspect logs:

```bash
journalctl -xe
sudo tail -f /var/log/auth.log
```

---

# BASE CHECKLIST

* [ ] System updated
* [ ] Automatic security updates enabled
* [ ] Non-root sudo user created
* [ ] Root SSH login disabled
* [ ] SSH key authentication enabled
* [ ] SSH password authentication disabled
* [ ] SSH port changed
* [ ] UFW firewall enabled
* [ ] Fail2Ban enabled
* [ ] Unused packages removed
* [ ] NGINX hardened with HTTPS
* [ ] Docker daemon not publicly exposed
* [ ] Basic monitoring tools installed

---