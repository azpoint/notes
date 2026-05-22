````md
# Linux `/etc` Configuration Files

The `/etc` directory is the standard location for system-wide configuration files in Linux.

---

# User & Authentication Configuration

## `/etc/passwd`

The main user account configuration file.

### Example Entry

```bash
root:x:0:0:root:/root:/bin/bash
````

### Structure

```text
username:password_placeholder:UID:GID:user_info:home_directory:login_shell
```

### Field Breakdown

| Field                  | Description                                                            |
| ---------------------- | ---------------------------------------------------------------------- |
| `username`             | Login name of the user                                                 |
| `password_placeholder` | Usually `x`, meaning the real password hash is stored in `/etc/shadow` |
| `UID`                  | User ID                                                                |
| `GID`                  | Primary Group ID                                                       |
| `user_info`            | Optional comment field (full name, description, etc.)                  |
| `home_directory`       | User's home directory                                                  |
| `login_shell`          | Default shell after login                                              |

### Important Notes

* `UID 0` always belongs to the `root` user
* System users usually have lower UIDs
* Normal users typically start from UID `1000`

---

## `/etc/group`

Stores group information.

### Purpose

Defines Linux groups and their members.

### Example Entry

```bash
developers:x:1001:user1,user2
```

### Structure

```text
group_name:password_placeholder:GID:group_members
```

### Basic Rules

* Every user must belong to at least one group
* Multiple users can belong to the same group
* A user can belong to multiple groups
* Each user has:

  * One **primary group**
  * Zero or more **secondary groups**

### Common Commands

```bash
groups username
id username
```

---

## `/etc/shadow`

Stores encrypted password information and password policies.

### Security Note

This file is readable only by `root`.

### Example Entry

```bash
user:$6$randomsalt$hashedpassword:18497:0:99999:7:::
```

---

# `/etc/shadow` Field Breakdown

```text
username:password:last_change:min:max:warn:inactive:expire:reserved
```

| Field         | Description                                           |
| ------------- | ----------------------------------------------------- |
| `username`    | User login name                                       |
| `password`    | Encrypted password hash                               |
| `last_change` | Days since Jan 1, 1970 when password was last changed |
| `min`         | Minimum days before password can be changed           |
| `max`         | Maximum password lifetime                             |
| `warn`        | Days before expiration to warn user                   |
| `inactive`    | Days after expiration before account is disabled      |
| `expire`      | Absolute account expiration date                      |
| `reserved`    | Reserved field                                        |

---

# Password Hash Algorithms

The password field usually follows this format:

```text
$id$salt$hash
```

| ID     | Algorithm |
| ------ | --------- |
| `$1$`  | MD5       |
| `$2a$` | Blowfish  |
| `$2y$` | Blowfish  |
| `$5$`  | SHA-256   |
| `$6$`  | SHA-512   |

### Important Notes

* Modern Linux systems commonly use SHA-512 (`$6$`)
* Strong passwords should contain:

  * Uppercase letters
  * Lowercase letters
  * Numbers
  * Special characters
* Recommended password length:

  * Minimum: 8–12 characters
  * Preferably longer

---

# `/etc/login.defs`

Configuration file for default login and password policies.

### Location

```bash
/etc/login.defs
```

### Purpose

Defines system-wide defaults such as:

* Password aging
* UID ranges
* Home directory behavior
* Mail settings
* Password expiration rules

### Common Settings

| Setting         | Purpose                               |
| --------------- | ------------------------------------- |
| `PASS_MAX_DAYS` | Maximum password age                  |
| `PASS_MIN_DAYS` | Minimum days between password changes |
| `PASS_WARN_AGE` | Warning days before expiration        |
| `UID_MIN`       | Starting UID for normal users         |

---

# `chage` Command

Used to modify password aging settings for users.

### Common Usage

#### View Password Aging Information

```bash
chage -l username
```

#### Set Maximum Password Age

```bash
chage -M 90 username
```

#### Force Password Change on Next Login

```bash
chage -d 0 username
```

---

# Quick Memory Summary

| File              | Purpose                              |
| ----------------- | ------------------------------------ |
| `/etc/passwd`     | User account information             |
| `/etc/group`      | Group definitions                    |
| `/etc/shadow`     | Password hashes & password policies  |
| `/etc/login.defs` | Default login/password configuration |

---

# Easy Mental Model

```text
passwd  -> Who the user is
group   -> Which groups the user belongs to
shadow  -> Passwords and expiration policies
login.defs -> Default password policy rules
```
