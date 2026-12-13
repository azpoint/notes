# Portable Ubuntu WSL2 --- installation and management guide

**Goal:** One Ubuntu 24.04 WSL2 installation stored on an external SSD,
usable from multiple Windows PCs under your chosen distro name. Docker
Engine and its data live inside the same virtual disk.


## NEVER FUCKING USE `wsl --unregister [Distro_Name]` IT DELETES THE ENTIRE FILESYSTEM INCLUDING THE VIRTUAL DRIVE OF THE DISTRO
## Assumptions

-   External SSD is `E:` and formatted as NTFS.
-   Temporary installation folder: `E:\WSL\Bootstrap`
-   Permanent portable folder: `E:\PortableLinux\Ubuntu`
-   Final WSL registration name: `MyUbuntu`

Replace these values if your drive letter or preferred name differs.

------------------------------------------------------------------------

## 1. Prepare WSL on the first PC

-   **Enable WSL2 and install its components; restart Windows if
    requested.**

    Terminal: **PowerShell (Administrator)**

    ``` powershell
    wsl --install --no-distribution
    ```

-   **Update WSL and set WSL2 as the default architecture.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --update
    wsl --set-default-version 2
    ```

## 2. Install Ubuntu on the external SSD

-   **Install Ubuntu 24.04 directly on the external SSD, without
    automatically launching it.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --install --distribution Ubuntu-24.04 --location "E:\WSL\Bootstrap" --no-launch
    ```

-   **Launch Ubuntu for its first-time initialization and create your
    Linux username and password.**

    Terminal: **PowerShell**

    ``` powershell
    wsl -d Ubuntu-24.04
    ```

-   **Exit Ubuntu after initialization.**

    Terminal: **Ubuntu**

    ``` bash
    exit
    ```

## 3. Convert it into your portable registration

-   **Shut down all WSL distributions and release the virtual disk.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --shutdown
    ```

-   **Locate the generated virtual disk.**

    Terminal: **PowerShell**

    ``` powershell
    Get-ChildItem "E:\WSL\Bootstrap" -Filter *.vhdx -Recurse
    ```

-   **Copy the virtual disk to its permanent portable location.**

    Terminal: **PowerShell**

    ``` powershell
    New-Item -ItemType Directory -Force "E:\PortableLinux\Ubuntu"
    Copy-Item "E:\WSL\Bootstrap\ext4.vhdx" "E:\PortableLinux\Ubuntu\ext4.vhdx"
    ```

-   **Unregister the original Ubuntu installation. This deletes its
    WSL-managed copy, so verify the backup exists first.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --unregister Ubuntu-24.04
    ```

-   **Register the copied VHDX using your chosen name.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --import-in-place MyUbuntu "E:\PortableLinux\Ubuntu\ext4.vhdx"
    ```

-   **Verify the registration and WSL2 status.**

    Terminal: **PowerShell**

    ``` powershell
    wsl -l -v
    ```

    Expected result: `MyUbuntu` should appear with version `2`.

## 4. Install Docker Engine inside Ubuntu

-   **Install Docker's repository prerequisites.**

    Terminal: **Ubuntu (`MyUbuntu`)**

    ``` bash
    sudo apt-get update
    sudo apt-get install -y ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc
    ```

-   **Add the official Docker APT repository.**

    Terminal: **Ubuntu**

    ``` bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```

-   **Install Docker Engine, CLI, containerd, Buildx and Compose.**

    Terminal: **Ubuntu**

    ``` bash
    sudo apt-get update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

-   **Enable systemd in WSL by adding `systemd=true` under the `[boot]`
    section in `/etc/wsl.conf`. Merge with existing settings rather than
    replacing them.**

    Terminal: **Ubuntu**

    ``` bash
    sudo nano /etc/wsl.conf
    ```

    Add:

    ``` ini
    [boot]
    systemd=true
    ```

-   **Add your Linux user to the Docker group so you can run Docker
    without `sudo`.**

    Terminal: **Ubuntu**

    ``` bash
    sudo usermod -aG docker "$USER"
    ```

-   **Restart WSL so systemd and group membership take effect.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --shutdown
    wsl -d MyUbuntu
    ```

-   **Verify Docker is running.**

    Terminal: **Ubuntu**

    ``` bash
    docker run hello-world
    ```

Docker documentation: https://docs.docker.com/engine/install/ubuntu/

## 5. Use the portable distro on another Windows PC

-   **Install or update WSL on the second PC (skip installation if
    already configured).**

    Terminal: **PowerShell (Administrator)**

    ``` powershell
    wsl --install --no-distribution
    ```

    ``` powershell
    wsl --update
    wsl --set-default-version 2
    ```

-   **Connect the external SSD and register the existing VHDX.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --import-in-place MyUbuntu "E:\PortableLinux\Ubuntu\ext4.vhdx"
    ```

-   **Verify and launch the distro.**

    Terminal: **PowerShell**

    ``` powershell
    wsl -l -v
    wsl -d MyUbuntu
    ```

No Ubuntu reinstall, no export, no file extraction. The existing Linux
filesystem and Docker installation are reused.

## 6. Everyday management

  ------------------------------------------------------------------------------------------
  Operation               Terminal                Command
  ----------------------- ----------------------- ------------------------------------------
  Launch distro           PowerShell              `wsl -d MyUbuntu`

  Open as root            PowerShell              `wsl -d MyUbuntu -u root`

  List distros            PowerShell              `wsl -l -v`

  Stop all WSL instances  PowerShell              `wsl --shutdown`

  Stop this distro        PowerShell              `wsl --terminate MyUbuntu`

  Update Ubuntu packages  Ubuntu                  `sudo apt update && sudo apt upgrade -y`

  Check Docker            Ubuntu                  `docker ps`

  Check Docker Compose    Ubuntu                  `docker compose version`

  Set default distro      PowerShell              `wsl --set-default MyUbuntu`
  ------------------------------------------------------------------------------------------

## 7. Safely disconnect and back up

-   **Shut down WSL before disconnecting the SSD.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --shutdown
    ```

-   **Create a backup of the complete Linux system.**

    Terminal: **PowerShell**

    ``` powershell
    Copy-Item "E:\PortableLinux\Ubuntu\ext4.vhdx" "F:\Backups\Ubuntu-backup.vhdx"
    ```

-   **Restore a backup by shutting down WSL, preserving the existing
    VHDX, and replacing it with the backup copy.**

    Terminal: **PowerShell**

    ``` powershell
    wsl --shutdown
    ```

    Then copy the backup over the VHDX while the distro is stopped and
    not mounted by WSL. If restoring under a different filename or
    location, register that VHDX with `wsl --import-in-place`.

## Important operating rules

1.  **One active host at a time.** Never run the same VHDX
    simultaneously on two Windows machines.
2.  **Always shut down before unplugging.** Don't rely on closing the
    terminal; WSL can continue running in the background.
3.  **Keep a backup.** The VHDX contains your entire Linux environment,
    including Docker images, containers, volumes and databases.
4.  **Keep the drive letter consistent.** Use `E:` on every machine, or
    adjust the registration path.
5.  **Use NTFS for the external SSD.** It supports the VHDX file and
    Windows file-management operations.

**Key concept:** The VHDX is the machine; the WSL registration is just
the Windows-side reference to it.

Microsoft documentation:
https://learn.microsoft.com/en-us/windows/wsl/basic-commands
