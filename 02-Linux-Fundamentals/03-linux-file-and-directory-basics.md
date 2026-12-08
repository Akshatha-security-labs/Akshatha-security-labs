# Linux File and Directory Basics

## Objective

Practise basic Linux commands for navigating directories, listing files, understanding file properties, creating files and directories, managing file content, and understanding Linux file permissions.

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

## 3. Linux File Permissions

Linux uses permissions to control who can read, modify and execute files, and who can access directories.

### 3.1 Understanding Permission Characters

Linux uses three basic permission types:

| Character | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission not granted |

The first character in a permission string identifies the file type:

| Character | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

### 3.2 Permission Groups

Linux permissions are assigned to three groups:

| Symbol | Meaning |
|---|---|
| `u` | User (owner) |
| `g` | Group |
| `o` | Others |
| `a` | All (owner, group and others) |

Example:

```text
-rwxrw-r--
```

Breaking it down:

- `-` = Regular file
- `rwx` = Owner has read, write and execute
- `rw-` = Group has read and write
- `r--` = Others have read only

### 3.3 Numeric Permissions with chmod

Linux uses numbers to represent file permissions.

Each permission has a numeric value:

| Number | Permission | Calculation |
|---|---|---|
| 0 | No permissions (`---`) | 0 |
| 1 | Execute (`--x`) | 1 |
| 2 | Write (`-w-`) | 2 |
| 3 | Write and execute (`-wx`) | 2 + 1 |
| 4 | Read (`r--`) | 4 |
| 5 | Read and execute (`r-x`) | 4 + 1 |
| 6 | Read and write (`rw-`) | 4 + 2 |
| 7 | Read, write and execute (`rwx`) | 4 + 2 + 1 |

Each digit in a three-digit permission value represents one permission group:

- First digit: Owner
- Second digit: Group
- Third digit: Others

#### Examples

| Command | Owner | Group | Others |
|---|---|---|---|
| `chmod 660 file.txt` | `rw-` | `rw-` | `---` |
| `chmod 755 file.txt` | `rwx` | `r-x` | `r-x` |
| `chmod 777 file.txt` | `rwx` | `rwx` | `rwx` |

#### Practising Numeric Permissions

Created a test file and checked its permissions:

```bash
touch permission-test.txt
ls -l permission-test.txt
```

Changed permissions using numeric values:

```bash
chmod 660 permission-test.txt
ls -l permission-test.txt

chmod 755 permission-test.txt
ls -l permission-test.txt
```

The permission string changed according to the numeric value used.

**Security note:** `777` grants read, write and execute permissions to everyone. Avoid using it unnecessarily because it can create security risks.

#### Practical Evidence – Numeric Permissions

![Numeric Permissions](screenshots/03-files-and-directory-basics/01-numeric-permissions.png)

### 3.4 Symbolic Permissions with chmod

Symbolic permissions use letters and operators to change file permissions.

#### Permission Groups

| Symbol | Meaning |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

#### Permission Operators

| Symbol | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set permissions exactly |

#### Examples of Symbolic Permissions

| Command | Meaning |
|---|---|
| `chmod g+w file.txt` | Add write permission to Group |
| `chmod g-w file.txt` | Remove write permission from Group |
| `chmod o-r file.txt` | Remove read permission from Others |
| `chmod u+x file.txt` | Add execute permission to Owner |
| `chmod u-w file.txt` | Remove write permission from Owner |
| `chmod a+x file.txt` | Add execute permission to everyone |
| `chmod g=rw file.txt` | Set Group permissions to read and write only |
| `chmod u=rx file.txt` | Set Owner permissions to read and execute only |
| `chmod a=r file.txt` | Set everyone to read-only permissions |
| `chmod o= file.txt` | Remove all permissions from Others |

#### Understanding the Operators

**`+` – Add permissions**

```bash
chmod g+w file.txt
```

Adds write permission to Group.

**`-` – Remove permissions**

```bash
chmod o-r file.txt
```

Removes read permission from Others.

**`=` – Set permissions exactly**

```bash
chmod u=rw file.txt
```

Sets Owner permissions to read and write only.

The equals operator replaces the existing permissions for the selected group.

For example:

```bash
chmod o= file.txt
```

Sets Others to have no permissions.

#### Practical Evidence – Symbolic Permissions

![Symbolic Permissions](screenshots/03-files-and-directory-basics/02-symbolic-permissions.png)

### 3.5 Checking File Permissions

Used `ls -l` to inspect file permissions:

```bash
ls -l permission-test.txt
```

Example output:

```text
-rw-rw-r-- 1 kali kali 0 Dec 7 20:47 permission-test.txt
```

The permission string shows the file type and permissions for Owner, Group and Others.

#### Practical Evidence – Users, Groups and Permissions

![Users, Groups and Permissions](screenshots/03-files-and-directory-basics/03-users-groups-permissions.png)

---

## 4. Creating a Hard Link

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

## 5. Directory Navigation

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

## 6. Creating and Removing Directories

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

## 7. Creating and Reading Files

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

## 8. Writing and Appending File Content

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

## 9. Command History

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

## 10. Commands Practised

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files and directories |
| `ls -l` | Detailed listing |
| `ls -a` | Show hidden entries |
| `ls -la` | Detailed listing including hidden entries |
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
| `chmod` | Change file permissions |

---

## 11. SOC Analyst Relevance

These commands provide foundational skills for:

- Navigating Linux systems
- Listing files and directories
- Checking file ownership and size
- Understanding file permissions
- Identifying which users and groups have access to files
- Understanding hard links
- Creating investigation notes
- Reviewing shell command history

Understanding Linux permissions is useful when investigating access-related security issues and checking whether files have appropriate permissions.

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
- Understanding Linux permission characters (`r`, `w`, `x`)
- Understanding permission groups (`u`, `g`, `o`, `a`)
- Understanding numeric permission values (0–7)
- Practising numeric permissions (`660`, `755`, `777`)
- Understanding symbolic permission operators (`+`, `-`, `=`)
- Practising symbolic permissions with `chmod`
- Checking file permissions using `ls -l`
