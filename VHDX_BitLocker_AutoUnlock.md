# Automating the Mounting and BitLocker Unlock of a virtual drive on Windows 11 `*.vhdx`

## Overview

The automation uses **two separate scheduled tasks**, executed in this
order:

1.  **Mount VHDX Drive** --- mounts `F:\path_to_virtual_drive_file.vhdx` as a virtual disk.
2.  **Unlock VHDX Drive** --- unlocks the BitLocker-encrypted volume
    inside that mounted disk, which is always assigned drive letter
    `N:`.

Keeping these responsibilities separate makes the setup easier to
troubleshoot. The mounting task does not handle BitLocker, and the
unlocking task does not mount or inspect the VHDX.

## Known paths and settings

---

Item Value

---

Windows account `Windows account name`

VHDX file `F:\Path to the virtual drive`

BitLocker volume inside the VHDX `N:`

Protected password file `C:\Path to password protected file`

Unlock script `C:\Path to unlock script file`

---

---

# Part 1 --- Automatically mount the VHDX

## 1. Create the mounting scheduled task

Open **Task Scheduler** and select **Create Task** (not _Create Basic
Task_).

### General tab

Setting Value

---

Name `Mount VHDX drive`
User account `account_name`
Security option Run only when user is logged on
Configure for Windows 11

The mounting action does not require the BitLocker password. Use the
same account for both tasks to keep the logon workflow consistent.

### Triggers tab

Create a trigger:

- Begin the task: **At log on**
- Specific user: `account_name`

### Actions tab

Create an action:

---

Field Value

---

Action Start a program

Program/script `powershell.exe`

Add arguments `-NoProfile -WindowStyle Hidden -Command "Mount-DiskImage -ImagePath 'F:\path_to_virtual_drive_file.vhdx'"`

---

The `-WindowStyle Hidden` argument hides the PowerShell window while the
VHDX is mounted.

### Conditions and Settings tabs

Configure these according to your preferences. In particular, disable
idle, network, or AC-power restrictions if they should not prevent
mounting.

Recommended Settings:

- Allow task to be run on demand.
- If the task is already running: **Do not start a new instance**.

Save the task.

## 2. Verify the mounting task

Right-click **Mount VHDX drive** and select **Run**.

Verify that the VHDX is mounted and that its volume appears as `N:`. For
example, run:

```powershell
Get-Volume -DriveLetter N
```

Do not proceed until the mounting task reliably makes `N:` available.

---

# Part 2 --- Store the BitLocker password securely

## 3. Create the DPAPI-protected password file

Sign in as `windows_account` and open PowerShell.

Run:

```powershell
$password = Read-Host "Enter Opera BitLocker password" -AsSecureString

$password | Export-Clixml -LiteralPath "C:\path_to_exported_to_DPAPI_password_protected_file"
```

Enter the **BitLocker password for the Opera VHDX** when prompted.

`Export-Clixml` stores the `SecureString` in a Windows-protected form
using DPAPI. On Windows, this protection is tied to the Windows user
account and computer context. The file is not a portable password backup
and should be imported under the same Windows account on the same
computer.

Do not put the BitLocker password directly into the PowerShell script or
Task Scheduler arguments.

## 4. Verify the password file

Run these commands under the same Windows account:

```powershell
$password = Import-Clixml -LiteralPath "C:\path_to_exported_to_DPAPI_password_protected_file"

$password.GetType().FullName
```

Expected output:

```text
System.Security.SecureString
```

If the import fails or returns `$null`, `Unlock-BitLocker` will report
that its `-Password` argument is null.

---

# Part 3 --- Automatically unlock the mounted VHDX

## 5. Verify that the imported password unlocks `N:`

First ensure that the mounting task has mounted the VHDX and its
BitLocker volume is available as `N:`.

Run:

```powershell
Unlock-BitLocker -MountPoint "N:" -Password $password -ErrorAction Stop
```

A successful result reports the volume and its BitLocker status. This
exact test was successful.

## 6. Create the unlock script

Create or edit this file:

`C:\path_to_unlock_script_file`

Its entire contents should be:

```powershell
$password = Import-Clixml -LiteralPath "C:\path_to_unlock_script_file"

Unlock-BitLocker -MountPoint "N:" -Password $password -ErrorAction Stop
```

That is all the script needs.

- It imports the protected password.
- It unlocks the existing BitLocker volume at `N:`.
- It does **not** mount the virtual drive.
- It does **not** change or replace the mounting task.

## 7. Create the unlocking scheduled task

In Task Scheduler, select **Create Task** (not _Create Basic Task_).

### General tab

Setting Value

---

Name `Unlock VHDX Drive`
User account `windows_account`
Security option Run only when user is logged on
Privileges Enable **Run with highest privileges**
Configure for Windows 11

Use the same Windows account that created `the exported password file`. The
DPAPI-protected password file must be imported in that account's
context.

### Triggers tab

Create a trigger:

- Begin the task: **At log on**
- Specific user: `windows_account`
- Enable **Delay task for:** 30 seconds

The delay is intended to give the mounting task time to finish. It is
not a guarantee: if mounting takes longer than 30 seconds, increase the
delay or otherwise ensure the unlock task starts only after the mount is
complete.

### Actions tab

Create an action:

---

Field Value

---

Action Start a program

Program/script `powershell.exe`

Add arguments `-NoProfile -ExecutionPolicy Bypass -File "C:\Users\Alejo_WS\Saved Games\nav\Unlock-Opera.ps1"`

Start in `C:\path_of_where_the_script_file_is`

---

### Conditions tab

Disable any conditions that would prevent the task from running when
needed, such as:

- Start the task only if the computer is idle.
- Start the task only if the computer is on AC power, if that
  restriction is unwanted.
- Start only if a particular network connection is available.

### Settings tab

Recommended:

- Allow task to be run on demand.
- If the task fails, restart every 1 minute, up to 3 times.
- Stop the task if it runs longer than 5 minutes.
- If the task is already running: **Do not start a new instance**.

Save the task.

---

# Part 4 --- Test the complete logon workflow

## 8. Test each task independently

1.  Right-click **Mount VHDX Drive** → **Run**.

2.  Verify that `N:` appears:

    ```powershell
    Get-Volume -DriveLetter N
    ```

3.  Right-click **Unlock VHDX Drive** → **Run**.

4.  Verify the BitLocker state:

    ```powershell
    Get-BitLockerVolume -MountPoint "N:" |
        Select-Object MountPoint, VolumeStatus, LockStatus
    ```

The expected `LockStatus` is `Unlocked`.

## 9. Test at logon

Once both tasks work on demand:

1.  Restart Windows or sign out and sign back in.
2.  Confirm that **Mount VHDX Drive** runs first and makes `N:`
    available.
3.  Confirm that **Unlock VHDX Drive** runs afterward and unlocks `N:`.

The 30-second trigger delay is a practical starting point, not a strict
dependency. If the VHDX takes longer to mount, increase the delay.

---

# Part 5 --- Troubleshooting

## `Cannot bind argument to parameter 'Password' because it is null`

The password variable did not contain a valid `SecureString`. Check the
import:

```powershell
$password = Import-Clixml -LiteralPath "C:\path_where_the_password_file_is"

$password.GetType().FullName
```

Expected:

```text
System.Security.SecureString
```

If the file was not created correctly, recreate it by following Part 2
while signed in as `windows_account`.

## The XML file cannot be found

Check the exact path:

```powershell
Test-Path -LiteralPath "C:\path_where_the_password_file_is"
```

It should return `True`.

## The mounting task does not make `N:` available

Check that:

- The task's program is `powershell.exe`.

- Its arguments are exactly:

  ```text
  -NoProfile -WindowStyle Hidden -Command "Mount-DiskImage -ImagePath 'F:\drive.vhdx'"
  ```

- The VHDX exists at `F:\drive.vhdx`.

- The task runs under the intended Windows account.

- The external drive `F:` is available when the task runs.

## The unlock script works manually but not from Task Scheduler

Check that:

- The task runs as `windows_account`.
- **Run with highest privileges** is enabled.
- **Run only when user is logged on** is selected for this setup.
- The mounting task has completed before the unlock task starts.
- The action's script path and **Start in** directory are exact.

For initial troubleshooting, you can temporarily add `-NoExit` to the
PowerShell arguments so the console remains open:

```text
-NoProfile -NoExit -ExecutionPolicy Bypass -File "C:\path_to_unlock_script_file"
```

Remove `-NoExit` after troubleshooting.

## The unlock task starts before the VHDX is mounted

The unlock script assumes the mounting task has already mounted the VHDX
and that its volume is available as `N:`. Increase the unlock task's
trigger delay if necessary. Do not add mounting commands to the unlock
script.

---

# Final arrangement

```text
Windows logon
    |
    +--> Task 1: Mount Opera VHDX
    |       powershell.exe
    |       Mount-DiskImage -ImagePath 'F:\drive.vhdx'
    |       |
    |       +--> Virtual disk becomes available
    |               |
    |               +--> BitLocker volume appears as N:
    |
    +--> Task 2: Unlock Opera VHDX
            powershell.exe
            |
            +--> Import Opera.xml as a SecureString
            |
            +--> Unlock-BitLocker -MountPoint "N:" -Password $password
```

**Final division of responsibilities:**

Task Responsibility

---

`Mount Opera VHDX` Mounts `F:\drive.vhdx`
`Unlock Opera VHDX` Unlocks BitLocker on `N:`

Keep the BitLocker recovery key backed up separately. The
DPAPI-protected XML file is a convenience for this Windows account and
computer, not a replacement for the recovery key.
