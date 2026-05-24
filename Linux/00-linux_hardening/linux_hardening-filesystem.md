# Linux Hardening Practices (Ubuntu)

## Securing Linux Filesystem

This reference focuses on Linux filesystem hardening fundamentals for Ubuntu systems. The goal is to reduce unauthorized access, privilege abuse, accidental exposure, and persistence opportunities.

---

## 1) File Types

Understanding Linux file types is foundational for auditing permissions, detecting anomalies, and troubleshooting privilege issues.

Common file types:

| Type             | Symbol | Description                |
| ---------------- | ------ | -------------------------- |
| Regular file     | `-`    | Standard data file         |
| Directory        | `d`    | Stores file entries        |
| Symbolic link    | `l`    | Pointer to another file    |
| Block device     | `b`    | Buffered device access     |
| Character device | `c`    | Raw device access          |
| Socket           | `s`    | IPC communication endpoint |
| Named pipe       | `p`    | FIFO communication         |

```bash
ls -l /etc/passwd
stat /etc/passwd
find /tmp -type l
```

### Hardening notes

* Watch for unexpected SUID binaries, world-writable directories, and suspicious symlinks.
* Audit device files under `/dev`.
* Restrict creation of unauthorized sockets and FIFOs in shared locations.

---

## 2) File Attributes

Linux extended attributes provide additional filesystem-level protections beyond standard permissions. They are especially useful for protecting critical configuration files.

Common attributes:

| Attribute | Meaning                   |
| --------- | ------------------------- |
| `i`       | Immutable file            |
| `a`       | Append-only               |
| `d`       | Exclude from dump utility |

```bash
sudo chattr +i /etc/passwd
sudo lsattr /etc/passwd
```

### Hardening notes

* Use immutable flags on critical configs after validation.
* Append-only logs help reduce tampering.
* Remember immutable files cannot be modified until the attribute is removed.

```bash
sudo chattr +a /var/log/auth.log
sudo chattr -i /etc/passwd
```

---

## 3) File Ownership and Permissions

Ownership and permission controls define who can read, write, or execute files. Poor permissions remain one of the most common Linux misconfigurations.

Permission model:

* User (`u`)
* Group (`g`)
* Others (`o`)

Permission bits:

* Read (`r`)
* Write (`w`)
* Execute (`x`)

```bash
ls -l /var/www
chmod 640 secrets.txt
chown root:root secrets.txt
```

### Special permissions

| Permission | Numeric | Purpose                               |
| ---------- | ------- | ------------------------------------- |
| SUID       | `4000`  | Execute as file owner                 |
| SGID       | `2000`  | Execute with group privileges         |
| Sticky bit | `1000`  | Restrict file deletion in shared dirs |

```bash
find / -perm -4000 -type f 2>/dev/null
chmod 1777 /tmp
```

### Hardening notes

* Minimize SUID/SGID binaries.
* Remove world-writable permissions where unnecessary.
* Keep ownership predictable and standardized.
* Ensure sensitive files are readable only by required users.

Example secure permissions:

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh
```

---

## 4) Access Control List (ACL)

ACLs provide fine-grained permissions beyond the traditional owner/group/other model. Useful for shared directories and operational delegation.

```bash
sudo apt install acl
setfacl -m u:alice:rwx /srv/shared
getfacl /srv/shared
```

### Default ACLs

Default ACLs automatically apply permissions to newly created files and directories.

```bash
setfacl -d -m g:devops:rwx /srv/shared
```

### Hardening notes

* Use ACLs to avoid overly permissive group access.
* Audit ACL sprawl periodically.
* Keep permission inheritance intentional and documented.

---

# Additional Filesystem Hardening Practices

## 5) Secure mount options

Apply restrictive mount flags to reduce execution and privilege escalation opportunities.

Common secure mount flags:

| Option   | Purpose                  |
| -------- | ------------------------ |
| `noexec` | Prevent binary execution |
| `nosuid` | Ignore SUID/SGID bits    |
| `nodev`  | Ignore device files      |

```bash
sudoedit /etc/fstab
# Example:
# tmpfs /tmp tmpfs defaults,noexec,nosuid,nodev 0 0
```

Apply changes:

```bash
sudo mount -o remount /tmp
```

### Recommended targets

* `/tmp`
* `/var/tmp`
* `/dev/shm`
* removable media

---

## 6) Protect sensitive files

Critical authentication and credential files require strict ownership and permissions.

```bash
ls -l /etc/shadow
chmod 640 /etc/shadow
chown root:shadow /etc/shadow
```

### Sensitive targets

* `/etc/shadow`
* `/etc/sudoers`
* SSH private keys
* application secrets
* cloud credentials

---

## 7) Detect world-writable files

World-writable files and directories frequently become privilege escalation or persistence vectors.

```bash
find / -xdev -type d -perm -0002 2>/dev/null
find / -xdev -type f -perm -0002 2>/dev/null
```

### Hardening notes

* Remove unnecessary write permissions.
* Validate sticky bit usage in shared directories.
* Review developer-created shared paths carefully.

---

## 8) Audit SUID and SGID binaries

SUID/SGID binaries execute with elevated privileges and are common escalation targets.

```bash
find / -perm /6000 -type f 2>/dev/null
```

### Hardening notes

* Remove unnecessary privileged binaries.
* Compare against a known-good baseline.
* Monitor for unexpected changes with file integrity tools.

---

## 9) Enable filesystem integrity monitoring

File integrity monitoring helps detect unauthorized changes to critical files.

Common tools:

* AIDE
* Tripwire
* Wazuh FIM

```bash
sudo apt install aide
sudo aideinit
sudo aide --check
```

---

## 10) Separate partitions for critical paths

Separating filesystems limits damage propagation and improves mount-level security control.

Recommended dedicated mounts when practical:

* `/home`
* `/tmp`
* `/var`
* `/var/log`
* `/var/tmp`

```bash
lsblk
mount | column -t
```

### Hardening notes

* Prevent log exhaustion from impacting root filesystem.
* Apply custom mount flags per partition.
* Simplify backup and recovery boundaries.

---

## 11) Encrypt sensitive data at rest

Filesystem encryption protects data if disks or snapshots are stolen.

Common approaches:

* LUKS/dm-crypt
* fscrypt
* encrypted backups

```bash
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup open /dev/sdb1 secure_data
```

---

## 12) Disable core dumps for sensitive systems

Core dumps may expose credentials, memory secrets, and application internals.

```bash
sudoedit /etc/security/limits.conf
# * hard core 0
ulimit -c 0
```

---

## 13) Secure temporary directories

Temporary directories are common abuse locations for symlink attacks and privilege escalation.

```bash
mount | grep /tmp
ls -ld /tmp
```

Expected permissions:

```bash
drwxrwxrwt
```

The sticky bit (`t`) prevents users from deleting files owned by others.

---

## 14) Use logging and auditing for filesystem events

Track access and modification of critical files using audit frameworks.

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
sudo ausearch -k passwd_changes
```

---

# Quick Filesystem Hardening Checklist

* Restrict file permissions aggressively
* Audit SUID/SGID binaries regularly
* Remove world-writable files where possible
* Protect sensitive configs with immutable flags
* Apply secure mount options (`noexec`, `nosuid`, `nodev`)
* Enable filesystem integrity monitoring
* Separate critical partitions
* Encrypt sensitive data at rest
* Audit filesystem changes continuously
* Harden `/tmp` and shared directories
