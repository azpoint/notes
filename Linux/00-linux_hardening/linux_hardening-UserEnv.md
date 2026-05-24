# Linux Hardening Practices (Ubuntu)

This is a practical reference for securing the **user environment** on Ubuntu systems. It focuses on account hygiene, password controls, authentication, privilege management, and user activity visibility.

## Securing User Environment

### 1) Create user account and change password

Create a named, non-root account for each person and set an initial password immediately. Never share accounts; accountability depends on one identity per human.

```bash
sudo adduser alice
sudo passwd alice
```

### 2) Change password parameters

Tune password aging and complexity-related defaults with `chage` and `/etc/login.defs`. This limits stale credentials and reduces long-lived risk.

> Main password policy file: `/etc/login.defs`

```bash
sudo chage -M 90 -m 1 -W 7 alice
grep -E 'PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE' /etc/login.defs
```

### 3) Set password policy

Enforce minimum length, quality checks, and reuse restrictions through PAM modules such as `pam_pwquality`. This makes weak passwords much harder to keep in circulation.

```bash
sudo apt install libpam-pwquality
sudoedit /etc/security/pwquality.conf
# Example settings:
# minlen = 14
# minclass = 3
# difok = 4
```

### 4) Lock or disable accounts

Disable accounts that are no longer needed instead of leaving them active. This is standard cleanup for contractors, temporary users, and deprovisioned staff.

```bash
sudo usermod -L bob      # lock password-based login
sudo usermod -s /usr/sbin/nologin bob
```

### 5) Lock or disable user accounts manually

For immediate containment, expire the account or set the shell to nologin. Use this when you suspect compromise or need a fast offboard.

```bash
sudo passwd -l carol
sudo usermod -e 1 carol
```

### 6) Lock user account after 3 failed attempts

Rate-limit authentication failures with PAM to slow brute-force attempts. This is a control, not a replacement for strong passwords or MFA.

```bash
sudo apt install libpam-faillock
sudoedit /etc/pam.d/common-auth
# Typical idea:
# auth required pam_faillock.so preauth silent deny=3 unlock_time=900
# auth [default=die] pam_faillock.so authfail deny=3 unlock_time=900
```

### 7) Restrict root login

Avoid direct root logins where possible; use `sudo` for controlled privilege elevation. This preserves auditability and reduces the blast radius of shared superuser access.

```bash
sudoedit /etc/ssh/sshd_config
# PermitRootLogin no
sudo systemctl restart ssh
```

### 8) Disable SSH access for a specific user

Block SSH access for accounts that should remain local-only or service-only. This is useful for break-glass accounts, batch users, and service identities.

```bash
sudoedit /etc/ssh/sshd_config
# DenyUsers baduser
sudo systemctl restart ssh
```

### 9) Limiting user account resources (`ulimit`)

Apply shell and session limits to reduce abuse, runaway processes, and resource exhaustion. This is especially useful on multi-user hosts.

```bash
sudoedit /etc/security/limits.conf
# alice hard nproc 200
# alice hard nofile 4096
ulimit -u
ulimit -n
```

### 10) Implement UID/GID policy

Keep UID/GID allocation consistent and predictable across systems. Stable identifiers make auditing, file ownership, and centralized identity integration much easier.

```bash
getent passwd alice
getent group devops
# Example local policy: reserve low UIDs for system accounts, standardize ranges for humans.
```

### 11) Centralized authentication service

Use LDAP, FreeIPA, Active Directory, or another identity provider to centralize authentication, lifecycle management, and policy enforcement. This reduces local account sprawl and improves deprovisioning.

```bash
sudo apt install sssd realmd
realm discover example.com
realm join example.com -U admin
```

### 12) sudo access (`/etc/sudoers`)

Grant only the commands users actually need. Prefer group-based rules, command whitelists, and `visudo` for safe editing.

```bash
sudo visudo
# %devops ALL=(root) /usr/bin/systemctl, /usr/bin/journalctl
```

### 13) Monitor user activity

Log authentication, privilege escalation, and high-risk actions. Monitoring is what turns a hardening policy into something you can actually verify.

```bash
sudo journalctl -u ssh
sudo grep sudo /var/log/auth.log
sudo apt install auditd
```

## Additional good practices for the user environment

### 14) Enforce SSH key authentication

Prefer SSH keys over passwords for admin access, and disable password auth where practical. This significantly lowers exposure to online guessing attacks.

```bash
sudoedit /etc/ssh/sshd_config
# PasswordAuthentication no
# PubkeyAuthentication yes
sudo systemctl restart ssh
```

### 15) Use MFA for privileged access

Add a second factor for VPN, SSH, or web-based admin portals. MFA is one of the highest-value controls for reducing account takeover risk.

```bash
# Example depends on your stack:
# Google Authenticator PAM, Duo, Okta, or FreeIPA OTP
```

### 16) Set a safe default umask

A restrictive umask prevents newly created files from becoming overly permissive by default. This is a simple control with large payoff.

```bash
sudoedit /etc/profile
# umask 027
umask
```

### 17) Restrict shell access for service accounts

Service accounts should usually not have interactive shells. This limits lateral movement if the account is abused.

```bash
sudo usermod -s /usr/sbin/nologin svc_backup
```

### 18) Limit session lifetime and idle time

Automatically close stale sessions to reduce unattended access risk. This matters on shared jump hosts and admin bastions.

```bash
sudoedit /etc/profile
# export TMOUT=900
```

### 19) Protect sensitive history and temporary files

Shell history and temp files often leak secrets. Keep histories tight and ensure temporary directories have correct permissions.

```bash
export HISTCONTROL=ignoreboth
chmod 1777 /tmp
```

### 20) Review local accounts regularly

Perform periodic account recertification to remove stale users, expired contractors, and unused privileged memberships. This is one of the easiest controls to neglect.

```bash
cut -d: -f1 /etc/passwd
getent group sudo
```

## Operational notes

* Prefer `sudo` over root shell access.
* Use centralized identity where possible.
* Treat service accounts separately from human users.
* Log authentication and privilege changes.
* Standardize these controls through configuration management.

## Quick baseline checklist

* Unique user per person
* Strong password policy and aging
* Account lockout on repeated failures
* Root login disabled over SSH
* SSH access restricted by user
* `sudo` rules minimized and audited
* Resource limits applied
* Centralized auth adopted where possible
* Activity logging enabled
* Stale accounts removed regularly
