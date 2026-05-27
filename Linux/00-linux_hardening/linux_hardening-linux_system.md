# Linux Hardening Practices (Ubuntu)

## Securing Linux System

This reference covers practical Linux system hardening controls for Ubuntu servers and workstations. The focus is operational security, attack surface reduction, service minimization, resilience, and maintainability.

---

## 1) Message of the Day (MOTD) and customizing MOTD

The Message of the Day displays login-time system information and legal notices. Avoid leaking sensitive system details to unauthorized users.

```bash
cat /etc/motd
ls /etc/update-motd.d/
```

Customize MOTD:

```bash
sudoedit /etc/motd
```

Dynamic MOTD scripts:

```bash
sudoedit /etc/update-motd.d/99-custom
chmod +x /etc/update-motd.d/99-custom
```

### Hardening notes

* Avoid exposing kernel versions, IP ranges, or infrastructure details.
* Include authorized-use warning banners where required.
* Keep login output concise and operationally useful.

---

## 2) Physical Server Security

Physical access often equals root access. Hardware-level protection is part of Linux hardening.

### Hardening measures

* Lock server rooms and racks.
* Use BIOS/UEFI passwords.
* Disable external boot devices.
* Enable disk encryption.
* Restrict console access.

Example checking boot order on Linux:

```bash
sudo efibootmgr
```

### Hardening notes

* Protect recovery media.
* Use tamper monitoring where possible.
* Treat cloud console access as privileged physical-equivalent access.

---

## 3) Remove unnecessary or orphan packages

Unused packages increase attack surface and patching overhead.

Remove orphan dependencies:

```bash
sudo apt autoremove
sudo apt autoclean
```

List installed packages:

```bash
dpkg -l
apt list --installed
```

### Hardening notes

* Remove compilers and debugging tools from production where possible.
* Minimize package footprint.
* Review package inventory periodically.

---

## 4) Keep kernel and system up to date

Security patches reduce exposure to known vulnerabilities and privilege escalation paths.

Update system:

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
```

Check kernel version:

```bash
uname -r
```

Enable unattended security updates:

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

### Hardening notes

* Reboot after critical kernel updates.
* Track CVEs relevant to your environment.
* Validate updates in staging before production rollout.

---

## 5) Stop and disable unwanted services

Unused services expose unnecessary network listeners and increase attack surface.

List active services:

```bash
systemctl list-units --type=service --state=running
```

Disable a service:

```bash
sudo systemctl stop apache2
sudo systemctl disable apache2
```

Check listening ports:

```bash
ss -tulpn
```

### Hardening notes

* Disable legacy protocols and insecure daemons.
* Prefer minimal server profiles.
* Audit services after package installation.

---

## 6) Separate disk partitions

Separate filesystems improve containment, reliability, and mount-level security controls.

Common isolated partitions:

* `/home`
* `/tmp`
* `/var`
* `/var/log`
* `/var/tmp`

Inspect mounted filesystems:

```bash
lsblk
mount | column -t
```

### Hardening notes

* Apply `noexec`, `nosuid`, and `nodev` where appropriate.
* Prevent log exhaustion from filling root filesystem.
* Improve backup granularity.

---

## 7) Disable Ctrl+Alt+Delete

Disable accidental or unauthorized reboots from local console access.

```bash
sudo systemctl mask ctrl-alt-del.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

### Hardening notes

* Especially relevant for shared physical environments.
* Combine with console access restrictions.

---

## 8) Running one service per system

Single-purpose systems reduce complexity, dependency overlap, and lateral impact during compromise.

### Example architecture

* One VM/container for database
* One VM/container for web server
* One VM/container for CI/CD runner

Container example:

```bash
docker ps
podman ps
```

### Hardening notes

* Easier patching and monitoring.
* Cleaner firewall policies.
* Better blast-radius isolation.

---

## 9) Change default console passwords

Default or weak local passwords are common compromise vectors.

Change user password:

```bash
sudo passwd username
```

Lock unused local accounts:

```bash
sudo passwd -l guest
```

### Hardening notes

* Enforce password rotation and complexity.
* Remove vendor defaults immediately.
* Prefer centralized identity where possible.

---

## 10) Disable USB stick detection

Restrict removable media to reduce malware introduction and data exfiltration.

Disable USB storage module:

```bash
echo 'blacklist usb-storage' | sudo tee /etc/modprobe.d/disable-usb-storage.conf
sudo modprobe -r usb-storage
```

Verify module:

```bash
lsmod | grep usb_storage
```

### Hardening notes

* Important for kiosks, servers, and sensitive environments.
* Coordinate with operational requirements before disabling.

---

## 11) Enable Network Time Protocol (NTP or Chronyd)

Accurate time synchronization is critical for logs, authentication, certificates, and distributed systems.

Ubuntu systemd-timesyncd:

```bash
timedatectl status
```

Install Chrony:

```bash
sudo apt install chrony
chronyc tracking
```

### Hardening notes

* Use trusted internal NTP servers in enterprise environments.
* Time drift breaks Kerberos, TLS validation, and log correlation.

---

## 12) Lockdown cronjobs

Cronjobs execute automatically and are often overlooked persistence vectors.

Inspect cron locations:

```bash
ls -la /etc/cron*
crontab -l
```

Restrict cron usage:

```bash
sudoedit /etc/cron.allow
sudoedit /etc/cron.deny
```

### Hardening notes

* Audit scheduled tasks regularly.
* Restrict writable cron directories.
* Monitor for suspicious persistence mechanisms.

---

## 13) Change SSH ports

Changing the SSH port reduces low-effort automated scanning noise. It is not a replacement for real security controls.

Edit SSH configuration:

```bash
sudoedit /etc/ssh/sshd_config
# Port 2222
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

### Hardening notes

* Combine with key authentication and fail2ban.
* Restrict SSH exposure with firewall rules.
* Avoid relying on port changes alone.

---

## 14) SELinux

SELinux enforces mandatory access controls (MAC) beyond traditional Unix permissions. It limits what processes can access even after compromise.

> Ubuntu commonly uses AppArmor by default, but SELinux can still be deployed.

Check SELinux status:

```bash
sestatus
```

Install SELinux:

```bash
sudo apt install selinux-basics selinux-policy-default
sudo selinux-activate
```

### SELinux modes

| Mode       | Description            |
| ---------- | ---------------------- |
| Enforcing  | Policy enforced        |
| Permissive | Violations logged only |
| Disabled   | SELinux inactive       |

SELinux config file:
/etc/selinux/config

Temporary permissive mode:

```bash
sudo setenforce 0
```

List the label of a file:
```bash
ls -lZ
```
List the label of a DIR:
```bash
ls -dZ
```
### Hardening notes

* Prefer enforcing mode after validation.
* Monitor AVC denials carefully.
* Mandatory Access Control significantly reduces post-exploitation movement.

---

## 15) Backups

Backups are part of security because recovery capability defines resilience after compromise, corruption, or ransomware.

5 Different Types of Backups

1- System backup
    Physical system (entire image using tools such as acronis, Veeam, Commvault etc.)
    Virtual system (snapshots)
2- Application backup (3td party application backup solution)
3- Database backup (Oracle dataguard, SQL backup etc.)
4- Filesystem backup (tar, gzip directoris etc.)
5- Disk backup or disk cloning (dd command)

---
Filesystem basic backup rsync example:

```bash
rsync -aAXv /etc /backup/
```

Compressed backup:

```bash
tar czf backup-etc.tar.gz /etc
```

### Hardening notes

* Test restores regularly.
* Keep offline or immutable backups.
* Encrypt sensitive backup archives.
* Apply retention policies.

---

# Additional Linux System Hardening Practices

## 16) Enable firewall policies

Restrict inbound and outbound traffic to only what is required.

Using UFW:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw enable
```

Check rules:

```bash
sudo ufw status verbose
```

---

## 17) Install intrusion prevention tools

Tools like fail2ban reduce brute-force exposure by banning abusive IPs.

```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
```

Check status:

```bash
sudo fail2ban-client status
```

---

## 18) Enable auditing and logging

Security visibility is essential for incident response and compliance.

Install auditd:

```bash
sudo apt install auditd
sudo systemctl enable auditd
```

View audit logs:

```bash
sudo ausearch -m LOGIN
```

---

## 19) Harden kernel parameters with sysctl

Kernel runtime parameters can reduce abuse vectors and improve network hardening.

Example settings:

```bash
sudoedit /etc/sysctl.conf
# net.ipv4.ip_forward = 0
# net.ipv4.conf.all.accept_redirects = 0
# net.ipv4.conf.all.send_redirects = 0
```

Apply changes:

```bash
sudo sysctl -p
```

---

## 20) Use AppArmor profiles

Ubuntu ships with AppArmor for application confinement.

Check status:

```bash
sudo aa-status
```

Enable a profile:

```bash
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx
```

### Hardening notes

* Prefer confinement for internet-facing services.
* Review denied operations before enforcing.

---

## 21) Secure boot process

Protect bootloader and kernel integrity.

Set GRUB password:

```bash
grub-mkpasswd-pbkdf2
```

Update GRUB configuration:

```bash
sudoedit /etc/grub.d/40_custom
sudo update-grub
```

---

## 22) Restrict compiler availability on production systems

Compilers may help attackers build tooling locally after compromise.

```bash
which gcc
sudo apt remove gcc
```

### Hardening notes

* More relevant for hardened appliances and minimal production nodes.
* Validate operational dependencies first.

---

## 23) Monitor system integrity

Detect unauthorized file or configuration changes.

AIDE example:

```bash
sudo apt install aide
sudo aideinit
sudo aide --check
```

---

# Quick Linux System Hardening Checklist

* Keep kernel and packages updated
* Disable unused services and ports
* Separate critical partitions
* Harden SSH access
* Restrict cronjobs and scheduled tasks
* Enable firewall rules
* Use SELinux or AppArmor confinement
* Synchronize time securely
* Audit logs and authentication activity
* Maintain tested encrypted backups
* Remove unnecessary software
* Protect physical and boot access
