# Linux Permissions and Ownership Practice

**Environment:** Kali Linux  
**Practice directory:** `~/Documents/practice_directory`  
**Practice period:** 14–19 December 2026  
**Topic:** Linux permissions, access checks, and file ownership

This document records the recent practical exercises captured in the learning log. Commands and results below are based on the recorded terminal activity. Where a complete terminal transcript was not retained, only the recorded output is included.

---

## Exercise 1: Set File Permissions to 744

**Date:** 14 December 2026

### Objective
Create `access_test.txt`, assign permission mode `744`, and verify the result.

### Concept
The numeric mode `744` gives the owner read, write, and execute permissions, while the group and others receive read-only permission.

| Category | Numeric value | Permissions |
|---|---:|---|
| Owner | 7 | Read, write, execute |
| Group | 4 | Read |
| Others | 4 | Read |

### Commands Used
```bash
cd Documents
mkdir practice_directory
cd practice_directory
touch access_test.txt
ls -l
chmod 744 access_test.txt
ls -l
```

### Output
Before changing permissions:

```text
-rw-rw-r-- 1 kay kay 0 Dec 14 11:35 access_test.txt
```

After `chmod 744`:

```text
-rwxr--r-- 1 kay kay 0 Dec 14 11:35 access_test.txt
```

### Observations
The permission mode changed from the initial `664` display to `744`. The final listing showed `rwxr--r--`, matching the requested owner, group, and others permissions.

### Troubleshooting
A separate shell warning was reported: `zsh: corrupt history file /home/kay/.zsh_history`. This warning was not caused by the permissions exercise and was not resolved as part of this task.

### Learning Outcome
Practised creating a working directory and file, setting numeric permissions with `chmod`, and verifying the result with `ls -l`.

---

## Exercise 2: Set File Permissions to 640

**Date:** 14 December 2026

### Objective
Create `confidential.txt` and allow the owner to read and write, the group to read, and others to have no permissions.

### Concept
The numeric mode `640` represents owner read/write (`6`), group read-only (`4`), and no permissions for others (`0`).

### Commands Used
```bash
touch confidential.txt
chmod 640 confidential.txt
ls -l
```

### Output
```text
-rw-r----- 1 kay kay 0 Dec 14 12:17 confidential.txt
```

### Observations
The displayed mode `-rw-r-----` confirmed that the file had permission mode `640`.

### Learning Outcome
Practised applying restrictive numeric permissions to a file.

---

## Exercise 3: Add Permissions Using Symbolic chmod

**Date:** 14 December 2026

### Objective
Modify `confidential.txt` so the owner has read, write, and execute permissions, the group has read and execute permissions, and others have no permissions.

### Concept
Symbolic `chmod` changes selected permission categories without replacing the complete numeric mode. The symbols `u` and `g` refer to the owner and group, while `+x` adds execute permission.

### Commands Used
```bash
chmod u+x confidential.txt
chmod g+x confidential.txt
ls -l
```

### Output
```text
-rwxr-x--- 1 kay kay 0 Dec 14 12:17 confidential.txt
```

### Observations
The file changed from mode `640` to `750`. Execute permission was added for the owner and group. No mistakes were recorded for this exercise.

### Learning Outcome
Practised adding permissions selectively with symbolic `chmod`.

---

## Exercise 4: Remove and Adjust Symbolic Permissions

**Date:** 14 December 2026

### Objective
Change `confidential.txt` so the owner has read/write, the group has read-only, and others have read-only permissions.

### Concept
The `-` operator removes a permission and the `+` operator adds one. The `u`, `g`, and `o` symbols select owner, group, and others.

### Commands Used
```bash
chmod u-x confidential.txt
chmod g-x confidential.txt
chmod o+r confidential.txt
ls -l
```

### Output
The recorded listing included:

```text
-rw-r--r-- 1 kay kay 0 Dec 14 12:17 confidential.txt
```

### Observations
Execute permission was removed from the owner and group, and read permission was added for others. The final mode was `644` (`-rw-r--r--`).

### Learning Outcome
Practised both removing and adding individual permissions using symbolic `chmod`.

---

## Exercise 5: Inspect Permissions with stat

**Date:** 14 December 2026

### Objective
Create `report.txt`, set its permissions to `640`, and inspect its metadata.

### Concept
The `stat` command displays detailed file metadata, including numeric and symbolic permission information, ownership, size, and timestamps.

### Commands Used
```bash
touch report.txt
chmod 640 report.txt
ls -l
stat report.txt
```

### Output
Relevant `ls -l` entry:

```text
-rw-r----- 1 kay kay 0 Dec 14 12:31 report.txt
```

Relevant `stat` output:

```text
File: report.txt
Size: 0
Access: (0640/-rw-r-----)
Uid: (1000/kay)
Gid: (1000/kay)
```

### Observations
Both `ls -l` and `stat` confirmed the expected `640` permission mode.

### Learning Outcome
Practised verifying permissions using both a directory listing and detailed file metadata.

---

## Exercise 6: Check File Access Using test and if

**Date:** 15 December 2026

### Objective
Check whether the current user can read, write, and execute `report.txt`, without changing its permissions or contents.

### Concept
The `test` command checks file conditions and returns an exit status. It does not normally print a result itself. An `if` statement can use that status to display a readable message.

| Test | Checks |
|---|---|
| `test -r` | Read access |
| `test -w` | Write access |
| `test -x` | Execute access |

### Commands Used
```bash
cd Documents/practice_directory
ls
test -r report.txt
test -w report.txt
test -x report.txt
if test -r report.txt; then echo "Allowed"; else echo "Denied"; fi
if test -w report.txt; then echo "Allowed"; else echo "Denied"; fi
if test -x report.txt; then echo "Allowed"; else echo "Denied"; fi
```

### Output
Directory listing:

```text
access_test.txt
confidential.txt
report.txt
```

Access-check results:

```text
Read check: Allowed
Write check: Allowed
Execute check: Denied
```

### Observations
The current user could read and write `report.txt`, but could not execute it. The initial standalone `test` commands produced no visible output because their result is returned through the command's exit status.

### Troubleshooting
Used `if`, `then`, and `else` to display `Allowed` or `Denied` based on each test result. No file permissions or contents were changed.

### Learning Outcome
Practised testing file access and using conditional shell statements to interpret exit statuses.

---

## Exercise 7: Practical Symbolic Permission Challenge

**Date:** 17 December 2026

### Objective
Configure `access_test.txt` with owner read/write/execute, group read/execute, and no permissions for others. Then test access.

### Concept
The target permission mode is `750`, represented as `-rwxr-x---`.

### Commands Used
```bash
chmod o-r access_test.txt
la -l
stat access_test.txt
chmod g+x access_test.txt
la -l access_test.txt
if test -r access_test.txt; then echo "ALLOWED"; else echo "DENIED"; fi
if test -w access_test.txt; then echo "ALLOWED"; else echo "DENIED"; fi
if test -x access_test.txt; then echo "ALLOWED"; else echo "DENIED"; fi
```

### Output
After removing read permission from others:

```text
-rwxr-----
```

The recorded `stat` result was:

```text
Access: (0740/-rwxr-----)
```

After adding group execute permission:

```text
-rwxr-x---
```

The three access checks each printed:

```text
ALLOWED
ALLOWED
ALLOWED
```

### Observations
The intermediate permission mode was `740`, because group execute permission was missing. The command `chmod g+x access_test.txt` changed it to `750`. The three access checks for the current user returned `ALLOWED`.

The recorded command was `la`, not `ls`. Its alias definition was not captured, so it is retained as entered rather than silently replaced.

### Troubleshooting
The missing group execute permission was corrected using `chmod g+x access_test.txt`. The saved multi-line shell transcript also contained continuation prompts such as `else>`; the conditional syntax is a useful item for later revision.

### Learning Outcome
Practised combining symbolic permission changes, metadata inspection, and conditional access checks.

---

## Exercise 8: Change File Ownership Using chown

**Date:** 19 December 2026

### Objective
Change the owner of `report.txt` to the existing system account `nobody`, then verify the ownership.

### Concept
Every Linux file has an owner and a group. The `chown` command changes ownership. Changing a file's owner generally requires elevated privileges.

### Commands Used
The following commands were entered during the exercise, including the unsuccessful attempts:

```bash
cat /etc/passwd
whoami
chown nobody report.txt
sudo chown nobobdy report.txt
sudo useradd nobody
sudo chown nobody report.txt
getent passwd nobody report.txt
ls -l report.txt
```

### Output and Observations

The account listing showed that `nobody` already existed:

```text
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
```

The `whoami` command returned:

```text
kay
```

The attempt to change ownership without elevated privileges returned:

```text
Operation not permitted
```

The next attempt used the misspelled account name `nobobdy` and returned an invalid-user error.

The attempt to create `nobody` returned:

```text
user 'nobody' already exists
```

The correct ownership-change command was then run:

```bash
sudo chown nobody report.txt
```

Final recorded verification:

```text
-rw-r----- 1 nobody kay 0 Dec 14 12:31 report.txt
```

The owner was changed to `nobody`; the group remained `kay`. The permissions remained `640`.

### Troubleshooting

1. **Operation not permitted:** The first `chown` attempt was run without elevated privileges. The ownership change was subsequently performed with `sudo`.
2. **Invalid user:** `nobobdy` was a spelling mistake. The correct existing account name was `nobody`.
3. **User already exists:** The `nobody` system account was already present, so creating it was unnecessary. The existing account was used.

### Learning Outcome
Practised inspecting local account information, identifying the current user, changing file ownership with `chown`, and verifying the result with `ls -l`. Also learned to distinguish permission errors from invalid account-name errors.

---

## Overall Learning Summary

These exercises covered several practical parts of Linux access control:

| Command | Purpose |
|---|---|
| `chmod` | Change file permissions |
| `ls -l` | View permissions and ownership in a listing |
| `stat` | Inspect detailed file metadata |
| `test` | Check file access conditions |
| `if` | Branch based on a command's exit status |
| `whoami` | Display the current username |
| `cat` | Display file contents |
| `chown` | Change file ownership |
| `getent` | Query system databases |
| `sudo` | Run a command with elevated privileges |

File permissions and ownership are fundamental access-control mechanisms. Understanding them helps when reviewing Linux accounts, investigating access failures, and assessing system security.
