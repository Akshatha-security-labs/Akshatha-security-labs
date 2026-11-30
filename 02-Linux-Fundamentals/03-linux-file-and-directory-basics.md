# Linux File and Directory Basics

## Objective

Practise basic Linux commands for navigating directories, listing files, understanding file properties, creating files and directories, and managing file content.

**Lab Environment:** Kali Linux  
**Learning Focus:** Linux Fundamentals for SOC Analyst

---

## 1. Listing Files and Directories

### `ls`

Lists files and directories in the current directory.

```bash
ls
```

### `ls -l`

Displays files and directories in long format.

```bash
ls -l
```

The output includes:

- File type and permissions
- Hard-link count
- Owner
- Group
- File size
- Modification date and time
- Filename

### `ls -a`

Displays hidden files and directories.

```bash
ls -a
```

### `ls -la`

Displays a detailed listing, including hidden files.

```bash
ls -la
```

### `ls -lh`

Displays file sizes in human-readable format.

```bash
ls -lh
```

---

## 2. Understanding File Properties

Example output:

```text
-rw-rw-r-- 1 kali kali 13 Nov 2 20:40 aaa
```

| Field | Description |
|---|---|
| `-rw-rw-r--` | File permissions |
| `1` | Hard-link count |
| `kali` | File owner |
| `kali` | Group |
| `13` | File size in bytes |
| `Nov 2 20:40` | Modification date and time |
| `aaa` | Filename |

### File Owner and Group

The owner is the user account that owns the file.

The group is the group associated with the file.

Example:

```text
-rw-r--r-- 1 root root 14 Oct 31 12:49 abc
```

Here:

- Owner: `root`
- Group: `root`

### File Size

The file size is displayed in the fifth column.

Example:

```text
-rw-rw-r-- 1 kali kali 13 Nov 2 20:40 aaa
```

The file size is 13 bytes.

### Hard-Link Count

The number in the second column represents the number of hard links pointing to the file's underlying data.

---

## 3. Creating a Hard Link

Create an empty file:

```bash
touch test.txt
```

Create a hard link:

```bash
ln test.txt test-link.txt
```

Check both filenames:

```bash
ls -l test.txt test-link.txt
```

Both filenames show a hard-link count of `2`.

The two filenames refer to the same underlying file data.

Verify this by writing content:

```bash
echo "Hello Linux" > test.txt
```

Read the content through the second filename:

```bash
cat test-link.txt
```

Output:

```text
Hello Linux
```

---

## 4. Directory Navigation

### `pwd`

Displays the current working directory.

```bash
pwd
```

### `cd`

Changes the current directory.

```bash
cd Documents
```

### `cd ..`

Moves to the parent directory.

```bash
cd ..
```

### `cd ~`

Moves to the user's home directory.

```bash
cd ~
```

### `cd /`

Moves to the root directory.

```bash
cd /
```

### Special Directory Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |

---

## 5. Creating and Removing Directories

### `mkdir`

Creates a directory.

```bash
mkdir linux-practice
```

Create a subdirectory:

```bash
mkdir day1
```

### `rmdir`

Removes an empty directory.

```bash
rmdir day1
```

Note: `rmdir` only removes empty directories.

---

## 6. Creating and Reading Files

### `touch`

Creates an empty file.

```bash
touch notes.txt
```

### `cat`

Displays file content.

```bash
cat notes.txt
```

### `echo`

Displays text or writes text into a file.

```bash
echo "Linux is important for SOC learning"
```

---

## 7. Writing and Appending File Content

### `>` – Overwrite

Writes content into a file. If the file already contains content, it replaces it.

```bash
echo "Linux practice Day 1" > notes.txt
```

### `>>` – Append

Adds content to the end of a file without replacing existing content.

```bash
echo "Learning commands for SOC" >> notes.txt
```

### Difference

| Operator | Purpose |
|---|---|
| `>` | Create or overwrite |
| `>>` | Append content |

---

## 8. Command History

### `history`

Displays previously entered commands.

```bash
history
```

### `history 10`

Displays the last 10 commands.

```bash
history 10
```

### Search History

```bash
history | grep cd
```

This searches command history for lines containing `cd`.

The pipe (`|`) sends the output of one command to another command.

### Repeat a Previous Command

```bash
!105
```

This executes history entry number 105.

Always check the command before repeating it.

---

## 9. Commands Practised

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files and directories |
| `ls -l` | Detailed listing |
| `ls -a` | Show hidden entries |
| `ls -lh` | Human-readable file sizes |
| `cd` | Change directory |
| `mkdir` | Create directory |
| `rmdir` | Remove empty directory |
| `touch` | Create empty file |
| `cat` | Read file content |
| `echo` | Display or write text |
| `ln` | Create a hard link |
| `history` | Display command history |
| `grep` | Search matching text |

---

## 10. SOC Analyst Relevance

These commands provide foundational skills for:

- Navigating Linux systems
- Listing files and directories
- Checking file ownership and size
- Understanding hard links
- Creating investigation notes
- Reviewing shell command history

Shell history can provide useful investigative clues, but it is not a complete or tamper-proof audit log.

---

## Learning Progress

Completed practical exercises:

- Linux directory navigation
- File and directory listing
- Understanding `ls -l` output
- File owner, group, size and hard-link count
- Creating and verifying hard links
- Creating and removing directories
- Creating and reading files
- Overwriting and appending file content
- Viewing command history
