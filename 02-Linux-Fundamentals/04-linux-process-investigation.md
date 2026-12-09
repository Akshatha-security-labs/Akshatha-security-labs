# Linux Process Investigation

## 1. Objective

Understand how to view running processes, monitor system resource usage and investigate parent-child process relationships using Linux commands.

## 2. Understanding Linux Processes

A process is a running instance of a program.

| Term | Meaning |
|---|---|
| PID | Process ID – unique identifier of a running process. |
| PPID | Parent Process ID – identifies the parent process. |
| USER | Account under which the process is running. |
| COMMAND | Program or command associated with the process. |

## 3. Commands Practised

| Command | Purpose |
|---|---|
| `ps` | Displays process information associated with the current terminal. |
| `ps -ef` | Displays processes with PID and PPID information. |
| `ps aux` | Displays detailed information about running processes. |
| `ps -p PID -o pid,ppid,user,comm` | Displays selected information about a specific process. |
| `grep` | Filters command output based on a search term. |
| `top` | Provides a continuously updating process and resource view. |
| `htop` | Provides an interactive process monitoring interface. |

## 4. Process Listing and Identification

Used `ps -ef` to view running processes and identify their PID and PPID values.

```bash
ps -ef | head -n 15
```

**Screenshot 1 – Process list with PID and PPID**

![Process list with PID and PPID](screenshots/04-process-investigation/01-process-list-pid-ppid.png)

## 5. Process and Resource Monitoring

### 5.1 Monitoring with top

Used `top` to observe running processes and system resource usage.

Useful keyboard shortcuts:

| Key | Purpose |
|---|---|
| `P` | Sort processes by CPU usage. |
| `M` | Sort processes by memory usage. |
| `T` | Sort processes by running time. |
| `q` | Quit top. |

**Screenshot 2 – Process monitoring using top**

![TOP process monitoring](screenshots/04-process-investigation/02-top-process-monitoring.png)

### 5.2 Interactive monitoring with htop

Installed and launched `htop` for interactive process monitoring.

Practised:

- Observing CPU usage.
- Checking memory (Mem) and swap (Swp).
- Viewing running processes.
- Using F5 to enable Tree View.

**Screenshot 3 – Interactive process monitoring using htop**

![HTOP process monitoring](screenshots/04-process-investigation/03-htop-process-monitoring.png)

## 6. Parent-Child Process Investigation

Used the following commands to investigate the SSH server process:

```bash
ps -ef | grep sshd
ps -p 26112 -o pid,ppid,user,comm
ps -p 1 -o pid,ppid,user,comm
```

### Practical Observation

Identified the following processes on Kali Linux:

| Process | PID | PPID |
|---|---:|---:|
| systemd | 1 | 0 |
| sshd | 26112 | 1 |

The SSH server process (`sshd`) had PPID `1`, identifying `systemd` as its parent process.

### Process Tree View

Used F5 in `htop` to display processes in a parent-child hierarchy.

**Screenshot 4 – Process hierarchy using htop Tree View**

![HTOP process tree view](screenshots/04-process-investigation/04-htop-process-tree-view.png)

## 7. Exploring Process Information Through /proc

Linux provides process-related information through the `/proc` virtual filesystem.

Practised:

```bash
ps -p 1 -o pid,ppid,user,stat,cmd
cat /proc/1/status | grep -E '^(Name|State|Pid|PPid|Uid|Gid):'
```

### Practical Observation

The output identified:

- Name: `systemd`
- PID: `1`
- PPID: `0`
- State: `S (sleeping)`

**Screenshot 5 – Inspecting systemd through /proc**

![Systemd PID 1 and proc status](screenshots/04-process-investigation/05-systemd-pid1-proc-status.png)

## 8. SOC Analyst Relevance

Process investigation is useful in security monitoring and incident investigation.

It helps an analyst:

- Identify running processes and their owners.
- Review CPU and memory consumption.
- Understand parent-child process relationships.
- Investigate unexpected or potentially suspicious processes.

## 9. Learning Progress

**Practised:**

- Basic process listing and inspection.
- Identifying PID and PPID.
- Filtering process output.
- Monitoring CPU and memory usage.
- Using `top` and `htop`.
- Exploring process relationships using Tree View.
- Inspecting process information through `/proc`.

**Further practice:** Continue investigating process behaviour and identifying unusual processes in a controlled lab environment.

---

*Environment: Kali Linux running in Oracle VirtualBox on Windows 11.*
