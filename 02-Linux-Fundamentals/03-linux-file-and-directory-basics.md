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

Changed permissions
