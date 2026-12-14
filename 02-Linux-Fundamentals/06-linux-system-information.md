# Linux System Information

## Objective

Practise basic Linux commands used to identify the current user, hostname, user and group information, kernel details, and system date and time.

**Lab Environment:** Kali Linux  
**Learning Focus:** Linux Fundamentals for SOC Analyst

---

## 1. Identifying the Current User – `whoami`

The `whoami` command displays the username of the currently logged-in user.

### Command

```bash
whoami
```

### Output

```text
kali
```

### Observation

The current logged-in user is `kali`.

---

## 2. Identifying the Hostname – `hostname`

The `hostname` command displays the name assigned to the computer.

### Command

```bash
hostname
```

### Output

```text
kali
```

### Observation

The hostname of the Kali Linux system is `kali`.

**Difference:**

- `whoami` displays the current username.
- `hostname` displays the computer name.

---

## 3. Checking User and Group Information – `id`

The `id` command displays the user's numeric ID, primary group ID, and group memberships.

### Command

```bash
id
```

### Output (Simplified for Public Documentation)

```text
uid=1000(kali) gid=1000(kali) groups=1000(kali),27(sudo)
```

### Understanding the Output

| Field | Meaning | Observed Value |
|---|---|---|
| `uid` | User ID | `1000` |
| `gid` | Primary Group ID | `1000` |
| `kali` | Username and primary group name | `kali` |
| `groups` | Group memberships shown | `kali`, `sudo` |

### Important Group Membership

| Group | Purpose |
|---|---|
| `sudo` | Allows authorised administrative commands |

### Observation

The current user `kali` has UID `1000` and primary GID `1000`.

The user belongs to the `sudo` group, which is important because it allows authorised administrative operations.

---

## 4. Checking Kernel and System Information – `uname -a`

The `uname` command displays system information. The `-a` option displays all available system information provided by the command.

### Command

```bash
uname -a
```

### Output

```text
Linux kali 6.19.14+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 6.19.14-1+kali1 (2026-05-05) x86_64 GNU/Linux
```

### Understanding the Output

| Field | Meaning | Observed Value |
|---|---|---|
| `Linux` | Operating system kernel | Linux |
| `kali` | Hostname | kali |
| `6.19.14+kali-amd64` | Kernel version | 6.19.14+kali-amd64 |
| `SMP` | Symmetric multiprocessing support | SMP |
| `PREEMPT_DYNAMIC` | Kernel preemption configuration | PREEMPT_DYNAMIC |
| `x86_64` | System architecture | 64-bit |
| `GNU/Linux` | Operating system environment | GNU/Linux |

### Observation

The system is running a Kali Linux kernel with version `6.19.14+kali-amd64` on a 64-bit architecture.

---

## 5. Checking System Date and Time – `date`

The `date` command displays the current system date and time.

### Command

```bash
date
```

### Output

```text
Mon Dec 14 01:16:00 PM CET 2026
```

### Understanding the Output

| Field | Value |
|---|---|
| Day | Monday |
| Date | 14 December 2026 |
| Time | 01:16 PM |
| Time zone | CET |
| Year | 2026 |

### Observation

The Kali Linux system clock displayed the date and time in Central European Time (CET).

---

## 6. Commands Practised

| Command | Purpose |
|---|---|
| `whoami` | Displays the current username |
| `hostname` | Displays the computer name |
| `id` | Displays user ID, group ID and group memberships |
| `uname -a` | Displays detailed kernel and system information |
| `date` | Displays system date and time |

---

## 7. SOC Analyst Relevance

These commands provide useful information during Linux system investigations.

- **User identification:** `whoami` helps identify which user is executing commands.
- **System identification:** `hostname` helps identify the machine being investigated.
- **Access and privileges:** `id` helps identify user and group memberships, including administrative group membership.
- **System information:** `uname -a` helps identify the kernel version and architecture when assessing system compatibility and potential vulnerabilities.
- **Timeline analysis:** `date` helps verify the system clock and time zone when correlating security events.

Accurate timestamps are particularly important when investigating events across multiple systems and correlating logs in a SIEM platform.

---

## 8. Practical Evidence

![Linux System Information](https://raw.githubusercontent.com/Akshatha-security-labs/Akshatha-security-labs/main/02-Linux-Fundamentals/screenshots/06-system-information/01-linux-system-information.png)

---

## 9. Learning Progress

Completed practical exercises:

- Identified the current Linux user using `whoami`.
- Identified the system hostname using `hostname`.
- Inspected user ID and primary group ID using `id`.
- Reviewed group membership and identified `sudo`.
- Checked kernel version and system architecture using `uname -a`.
- Checked system date and time using `date`.
- Understood the relevance of user identity, privileges, system information and timestamps in SOC investigations.
