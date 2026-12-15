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

## 10. Copying and Moving Files

### 10.1 `cp` – Copy Files

The `cp` command copies files from one location to another.

Create a test file:

```bash
touch original.txt
```

Copy the file:

```bash
cp original.txt copy.txt
```

Verify the copied file:

```bash
ls -l
```

Check its content:

```bash
cat copy.txt
```

The copied file is a separate file from the original.

### 10.2 `mv` – Move or Rename Files

The `mv` command is used to move files between directories or rename files.

#### Rename a File

```bash
mv copy.txt renamed-copy.txt
```

Verify the renamed file:

```bash
ls -l
```

#### Create a Directory

```bash
mkdir archive
```

#### Move a File into a Directory

```bash
mv renamed-copy.txt archive/
```

Verify the file location:

```bash
ls -l archive/
```

The file is now inside the `archive` directory.

### Useful Command Difference

| Command | Purpose |
|---|---|
| `cp` | Copies a file |
| `mv` | Moves or renames a file |

#### Practical Evidence – Copying Files

![Copy Files](screenshots/03-files-and-directory-basics/04-copy-files.png)

#### Practical Evidence – Moving and Renaming Files

![Move and Rename Files](screenshots/03-files-and-directory-basics/05-move-rename-files.png)

---

## 11. Removing Files and Directories

Linux provides commands to remove files and directories.

**Important:** Be careful when using deletion commands. Files removed with `rm` are generally not moved to a recycle bin.

### 11.1 `rm` – Remove a File

Create a test file:

```bash
touch delete-me.txt
```

Remove the file:

```bash
rm delete-me.txt
```

Verify that it has been removed:

```bash
ls -l
```

### 11.2 `rm -i` – Interactive Removal

The `-i` option asks for confirmation before removing a file.

Create a test file:

```bash
touch delete-me.txt
```

Run:

```bash
rm -i delete-me.txt
```

Linux asks for confirmation:

```text
rm: remove regular empty file 'delete-me.txt'?
```

Enter `y` to confirm removal.

### 11.3 `rm -r` – Remove a Directory and Its Contents

The `-r` option means recursive. It removes a directory and its contents, including files and subdirectories.

Create a test directory and file:

```bash
mkdir test-delete
touch test-delete/sample.txt
```

Remove the directory and its contents:

```bash
rm -r test-delete
```

Verify that the directory has been removed:

```bash
ls -l
```

**Security note:** Always verify the target path before running `rm -r`. Avoid using recursive deletion on directories unless you are certain they are safe to remove.

#### Practical Evidence – Removing Files and Directories

![Remove Files and Directories](screenshots/03-files-and-directory-basics/06-remove-files-directories.png)

---

## 12. Identifying and Finding Files

These commands help identify file types and locate files within directories.

### 12.1 `file` – Identify File Type

The `file` command identifies the type of a file based on its contents and characteristics.

Check a file:

```bash
file original.txt
```

Check a file inside a directory:

```bash
file archive/renamed-copy.txt
```

Example output:

```text
original.txt: ASCII text
```

This indicates that the file contains plain ASCII text.

The extension alone does not always determine the actual file type. The `file` command helps inspect what a file really contains.

#### Practical Evidence – Identifying File Types

![File Types](screenshots/03-files-and-directory-basics/07-file-types.png)

### 12.2 `find` – Search for Files and Directories

The `find` command searches for files and directories within a specified location.

#### Find All Files

```bash
find . -type f
```

Explanation:

- `find` – Search for files and directories.
- `.` – Start searching from the current directory.
- `-type f` – Display regular files only.

#### Find Files by Name

```bash
find . -name "*.txt"
```

This searches for files with the `.txt` extension.

The quotation marks protect the wildcard pattern from being expanded by the shell before `find` processes it.

#### Find Directories Only

```bash
find . -type d
```

The `-type d` option searches for directories only.

### Useful `find` Options

| Option | Meaning |
|---|---|
| `-type f` | Search for regular files |
| `-type d` | Search for directories |
| `-name` | Search by filename or pattern |

#### Practical Evidence – Finding Files

![Find Files](screenshots/03-files-and-directory-basics/08-find-files.png)

---

## 13. Inspecting File Metadata with `stat`

The `stat` command displays detailed information about a file, including its size, permissions, ownership, inode and timestamps.

### Command

```bash
stat suspicious.txt
```

### Information Displayed

| Field | Description |
|---|---|
| Size | File size in bytes |
| Inode | Filesystem identifier for the file |
| Links | Number of hard links |
| Uid | User ID of the owner |
| Gid | Group ID associated with the file |
| Access | Last access time |
| Modify | Last content modification time |
| Change | Last metadata change time |
| Birth | File creation time, when supported by the filesystem |

### Practical Exercise

Created a test file:

```bash
touch suspicious.txt
stat suspicious.txt
```

Initially, the file size was 0 bytes.

Added content:

```bash
echo "This is a test file for SOC investigation" > suspicious.txt
```

Checked the metadata again:

```bash
stat suspicious.txt
```

Observed:

- File size increased from 0 to 42 bytes.
- The inode remained unchanged.
- The Modify (mtime) and Change (ctime) timestamps updated.
- Birth time remained unchanged.

### SOC Analyst Relevance

`stat` helps investigate file ownership, permissions, size and timestamps. These details can support investigations of suspicious file modifications.

**Note:** File timestamps can be manipulated and should be correlated with other evidence.

#### Practical Evidence – File Metadata

![File Metadata and Ownership](screenshots/03-files-and-directory-basics/09-stat-chown-file-metadata.png)

---

## 14. Changing File Ownership with `chown`

The `chown` command changes the owner and/or group associated with a file. Administrative privileges are generally required to change ownership.

### Changing the Owner

```bash
sudo chown root suspicious.txt
```

This changed the file owner from `kali` to `root`, while the group remained `kali`.

### Changing Owner and Group

```bash
sudo chown kali:adm suspicious.txt
```

This changed:

- Owner: `kali`
- Group: `adm`

### Restoring Original Ownership

```bash
sudo chown kali:kali suspicious.txt
```

Verified the changes:

```bash
ls -l suspicious.txt
stat suspicious.txt
```

The original ownership was restored to `kali:kali`.

The Change (ctime) timestamp updated when ownership metadata changed.

### SOC Analyst Relevance

Unexpected file ownership or group changes may indicate unauthorised activity. Analysts can inspect ownership and correlate changes with authentication and audit logs.

---

## 15. Executing Bash Scripts and File Permissions

A Bash script can be executed in different ways depending on its permissions and how it is invoked.

### Creating a Test Script

Created a file using nano:

```bash
nano test.sh
```

Script content:

```bash
#!/bin/bash
echo "My first executable Bash script"
```

### Checking Initial Permissions

```bash
ls -l test.sh
```

Initial output:

```text
-rw-rw-r-- 1 kali kali 51 test.sh
```

The file did not have execute permission.

Attempting direct execution:

```bash
./test.sh
```

Result:

```text
zsh: permission denied: ./test.sh
```

### Adding Execute Permission

```bash
chmod +x test.sh
```

Verified:

```bash
ls -l test.sh
```

Output:

```text
-rwxrwxr-x 1 kali kali 51 test.sh
```

The script executed successfully:

```bash
./test.sh
```

Output:

```text
My first executable Bash script
```

### Removing Execute Permission

```bash
chmod -x test.sh
```

After removing execute permission:

- `bash test.sh` still executed because the file was readable.
- `./test.sh` failed because execute permission had been removed.

### Understanding the Difference

| Command | Requirement / Purpose |
|---|---|
| `./test.sh` | Executes the script directly; execute permission is required |
| `bash test.sh` | Runs the script through Bash; the file must be readable |
| `chmod +x test.sh` | Adds execute permission for owner, group and others |
| `chmod -x test.sh` | Removes execute permission for owner, group and others |
| `chmod u+x test.sh` | Adds execute permission for the owner only |

### SOC Analyst Relevance

When investigating suspicious scripts, analysts should examine file permissions, ownership, contents and execution context. Unexpected executable permissions may deserve further investigation.

#### Practical Evidence – Bash Script Permissions

![Bash Script Permissions](screenshots/03-files-and-directory-basics/10-chmod-executable-script.png)

---

## 16. Commands Practised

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
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `rm -i` | Remove files after confirmation |
| `rm -r` | Remove directories and their contents recursively |
| `file` | Identify file types |
| `find` | Search for files and directories |
| `find -type f` | Find regular files |
| `find -type d` | Find directories |
| `find -name` | Find files by name or pattern |
| `stat` | Display detailed file metadata |
| `chown` | Change file owner and/or group |
| `sudo chown` | Change ownership with administrative privileges |
| `chmod +x` | Add execute permission |
| `chmod -x` | Remove execute permission |
| `bash script.sh` | Execute a readable script through Bash |

---

## 17. SOC Analyst Relevance

These commands provide foundational skills for:

- Navigating Linux systems.
- Listing files and directories.
- Checking file ownership and size.
- Understanding file permissions.
- Identifying which users and groups have access to files.
- Understanding hard links.
- Copying, moving and organising files.
- Identifying file types.
- Locating files and directories during an investigation.
- Creating investigation notes.
- Reviewing shell command history.
- Inspecting file metadata and timestamps using `stat`.
- Checking file ownership and group changes using `chown`.
- Reviewing executable permissions and basic script execution behaviour.

Understanding Linux permissions is useful when investigating access-related security issues and checking whether files have appropriate permissions.

File identification and search commands can help an analyst locate relevant files, inspect suspicious files and navigate directories during an investigation.

Copying and moving files are useful when organising investigation evidence. Analysts should take care not to alter or delete original evidence.

The `stat` and `chown` commands help analysts inspect file metadata and ownership. Script permission checks can help identify files that have been made executable unexpectedly.

Shell history can provide useful investigative clues, but it is not a complete or tamper-proof audit log.

---

## 18. Learning Progress

Completed practical exercises:

- Linux directory navigation.
- File and directory listing.
- Understanding `ls -l` output.
- File owner, group, size and hard-link count.
- Creating and verifying hard links.
- Creating and removing directories.
- Creating and reading files.
- Overwriting and appending file content.
- Viewing command history.
- Understanding Linux permission characters (`r`, `w`, `x`).
- Understanding permission groups (`u`, `g`, `o`, `a`).
- Understanding numeric permission values (0–7).
- Practising numeric permissions (`660`, `755`, `777`).
- Understanding symbolic permission operators (`+`, `-`, `=`).
- Practising symbolic permissions with `chmod`.
- Checking file permissions using `ls -l`.
- Copying files using `cp`.
- Renaming files using `mv`.
- Moving files into directories using `mv`.
- Removing files using `rm`.
- Removing files with confirmation using `rm -i`.
- Removing directories and their contents using `rm -r`.
- Identifying file types using `file`.
- Finding regular files using `find -type f`.
- Finding directories using `find -type d`.
- Searching for files by name using `find -name`.
- Inspecting file metadata using `stat`.
- Checking file size, inode, ownership and timestamps.
- Changing file ownership and group using `chown`.
- Restoring original file ownership after the exercise.
- Creating and inspecting a basic Bash script.
- Adding and removing execute permissions using `chmod`.
- Comparing direct script execution (`./test.sh`) with execution through Bash (`bash test.sh`).
