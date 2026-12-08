# Linux Directory Structure

## 1. Overview

Linux uses a hierarchical filesystem structure that starts from the root directory (`/`).

Understanding the directory structure helps users and security analysts locate system files, user data, configuration files and logs.

## 2. Linux Directory Structure – Flowchart

```mermaid
flowchart TD
    A["/ Root Directory"]
    A --> B["/home - User files"]
    A --> C["/root - Root user's home"]
    A --> D["/etc - Configuration"]
    A --> E["/var - Variable data"]
    E --> E1["/var/log - System logs"]
    A --> F["/boot - Boot files"]
    A --> G["/dev - Device files"]
    A --> H["/proc - Process information"]
    A --> I["/sys - Kernel and device information"]
    A --> J["/tmp - Temporary files"]
    A --> K["/run - Runtime information"]
    A --> L["/usr - Applications and utilities"]
    A --> M["/opt - Optional software"]
    A --> N["/mnt and /media - Mount points"]
    A --> O["/srv - Service data"]
```

## 3. Important Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the Linux filesystem |
| `/root` | Home directory of the root user |
| `/home` | Contains home directories of normal users |
| `/bin` | Contains essential command executables; on this Kali system, it links to `/usr/bin` |
| `/usr` | Contains applications, utilities, libraries and shared resources |
| `/sbin` | Contains system administration commands; on this Kali system, it links to `/usr/sbin` |
| `/etc` | Contains system and application configuration files |
| `/lib` | Contains libraries required by programs; on this Kali system, it links to `/usr/lib` |
| `/var` | Contains variable data, including system logs |
| `/tmp` | Stores temporary files |
| `/boot` | Contains files needed to start the operating system, including the Linux kernel |
| `/dev` | Contains device files used to interact with hardware and virtual devices |
| `/proc` | Virtual filesystem providing process and system information |
| `/sys` | Virtual filesystem providing device and kernel information |
| `/run` | Stores temporary runtime information used by system services |
| `/opt` | Used for optional or third-party software |
| `/mnt` | Commonly used as a temporary mount point for filesystems |
| `/media` | Commonly used for removable devices such as USB drives |
| `/srv` | Stores data provided by services, such as file-transfer services |

## 4. Practical Exploration

The following commands were practised in Kali Linux to explore the filesystem:

```bash
# Display the current directory
pwd

# List directories and files under root
ls /

# Explore system configuration files
ls /etc

# Explore system logs
ls /var/log

# Explore the home directory
ls -la /home/kali

# Check root directory permissions
ls -ld /root

# Explore temporary files
ls -la /tmp

# Explore process and system information
ls /proc
cat /proc/cpuinfo
cat /proc/meminfo

# Explore boot files
ls /boot

# Explore device files
ls /dev

# Explore applications and shared resources
ls /usr

# Explore optional software
ls /opt

# Explore mount directories
ls -la /mnt
ls -la /media

# Explore runtime information
ls -la /run

# Explore kernel and device information
ls /sys

# Explore service data
ls -la /srv
```

## 5. Practical Observations

During the practical exercises, the following observations were made:

- `/bin`, `/lib` and `/sbin` appeared as symbolic links to locations under `/usr`.
- `/etc/passwd` contained general user account information.
- `/etc/shadow` had restricted permissions.
- `/var/log` contained authentication logs and other system logs.
- `/home/kali` contained user files and hidden configuration files.
- Access to `/root` was restricted for the normal Kali user.
- `/tmp` had temporary files and special permissions.
- `/proc` and `/sys` provided system and device information.
- `/opt` contained Microsoft and Splunk Forwarder directories in this environment.
- `/srv` contained a `tftp` directory.

## 6. Security Operations Relevance

Understanding Linux directories is useful during basic SOC investigations:

- `/etc`: Useful when examining system configuration and account information.
- `/var/log`: Important when investigating authentication events and system activity.
- `/home`: Helps locate files associated with normal user accounts.
- `/root`: Contains files belonging to the privileged root account.
- `/tmp`: Can contain temporary files that may be relevant during an investigation.
- `/proc` and `/sys`: Provide information about running processes, devices and the system.

## 7. Key Takeaways

- The Linux filesystem starts from `/`.
- `/root` and `/home` serve different user accounts.
- `/etc` contains configuration files.
- `/var/log` is an important location for security log investigations.
- `/proc` and `/sys` are virtual filesystems.
- Linux directory knowledge helps analysts navigate a system during investigations.

## 8. Practical Environment

- Operating System: Kali Linux
- Virtualization: Oracle VirtualBox
- Host Operating System: Windows 11

**Status:** Beginner-level directory structure exploration completed through practical exercises.

## 9. Screenshots and Practical Evidence

### Linux Directory Structure Exploration

The following screenshot shows my practical exploration of the Linux directory structure using Kali Linux terminal commands.

![Linux Directory Structure](screenshots/01-directory-structure/01-linux-directory-structure.png)
