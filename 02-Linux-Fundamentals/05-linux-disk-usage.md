# Linux Disk Usage Fundamentals

## 1. Objective

Understand how to check filesystem usage, identify directory sizes and recognise basic disk-space issues using Linux commands.

## 2. Commands Practised

| Command | Purpose |
|---|---|
| `df -h` | Displays filesystem disk usage in human-readable units. |
| `df -h /tmp` | Displays disk usage for the filesystem containing `/tmp`. |
| `du -sh /home/kali` | Displays the total size of the home directory. |
| `du -sh /var/log` | Displays the total size of the log directory. |
| `sudo du -sh /var/log` | Checks log directory size with elevated privileges. |
| `ls -ld /var/log` | Displays directory permissions and ownership. |
| `groups` | Displays the groups associated with the current user. |

## 3. Checking Filesystem Usage with df

Used:

```bash
df -h
```

The `-h` option displays sizes in human-readable units such as MB and GB.

### Practical Observation

The root filesystem (`/dev/sda1`) showed:

| Property | Observed value |
|---|---:|
| Total size | 79 GB |
| Used space | 18 GB |
| Available space | 58 GB |
| Usage | 24% |

Also checked the filesystem containing `/tmp` using:

```bash
df -h /tmp
```

## 4. Checking Directory Sizes with du

Practised checking the size of individual directories.

```bash
du -sh /home/kali
du -sh /var/log
```

### Practical Observations

| Directory | Observed size |
|---|---:|
| `/home/kali` | 584 MB |
| `/var/log` | 509 MB |

The `-s` option displays a summary, while `-h` displays the size in human-readable units.

## 5. Understanding Permissions When Checking Log Directories

When running:

```bash
du -sh /var/log
```

some subdirectories returned `Permission denied` messages.

Checked directory permissions using:

```bash
ls -ld /var/log
```

The directory was owned by `root:root`.

Then used:

```bash
sudo du -sh /var/log
```

The command completed the size calculation and reported approximately 509 MB.

This demonstrated how Linux permissions can restrict access to system directories.

## 6. Screenshot Evidence

### Disk Usage Investigation

The following screenshot shows practical exercises using `df`, `du`, `ls -ld`, `groups` and `sudo`.

![Linux Disk Usage Investigation](https://raw.githubusercontent.com/Akshatha-security-labs/Akshatha-security-labs/main/02-Linux-Fundamentals/screenshots/02-disk-usage/01-linux-disk-usage.png)

## 7. SOC Analyst Relevance

Basic disk-usage knowledge is useful for Junior SOC Analysts because:

- Security logs require sufficient disk space for storage.
- High disk usage can affect log collection and system operations.
- Log directories are important locations during investigations.
- Permission restrictions help protect sensitive system information.

## 8. Learning Progress

**Practised:**

- Checking filesystem usage with `df -h`.
- Checking individual directory sizes with `du -sh`.
- Investigating `/var/log` directory size.
- Understanding permission-denied messages.
- Using `sudo` for a privileged disk-usage check.

**Further practice:** Learn to recognise unusually high disk usage and understand its possible impact on system logging.

---

*Environment: Kali Linux running in Oracle VirtualBox on Windows 11.*
