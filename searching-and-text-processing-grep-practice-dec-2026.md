# Module 5: Searching and Text Processing
## Practical Exercise Log: grep

**Environment:** Kali Linux  
**Practice date:** 30 December 2026  
**Module:** Searching and Text Processing  
**File being searched:** `/etc/passwd`

This document records the `grep` commands that were actually entered during the recent practice session. Output is included only where it was retained in the conversation. Some long command results were truncated in the saved transcript, so they are described rather than reconstructed.

---

## Objective

Practise searching text in `/etc/passwd` using `grep` and several options. The exercises demonstrate how to find matching lines, filter by line position or word boundaries, count matches, display line numbers, and print only the matching text.

## Concept

`grep` searches input for lines matching a pattern. By default, it prints each matching line. Options change how matching works or how results are displayed.

## Commands Used and Results

### 1. Basic pattern search

**Command**
```bash
grep "root" /etc/passwd
```

**Retained output**
```text
root:x:0:0:root:/root:/usr/bin/zsh
nm-openvpn:x:972:972:NetworkManager OpenVPN:/var/lib/openvpn/chroot:/usr/sbin/nologin
```

**Observation**

The command matched the text `root` anywhere in a line. This is why the `nm-openvpn` entry also appeared: its path contains `/chroot`.

### 2. Match lines beginning with a pattern

**Command**
```bash
grep ^"root" /etc/passwd
```

**Retained output**
```text
root:x:0:0:root:/root:/usr/bin/zsh
```

**Observation**

The `^` anchor matches the beginning of a line. The `nm-openvpn` entry was not returned because its line does not begin with `root`.

### 3. Count matching lines

**Command**
```bash
grep -c "root" /etc/passwd
```

**Retained output**
```text
2
```

**Observation**

The `-c` option displays the number of matching lines rather than printing those lines.

### 4. Display line numbers

**Command**
```bash
grep -n "root" /etc/passwd
```

**Retained result**

The matching entries were reported at line numbers **1** and **47**. The saved transcript retained the line numbers but not a complete copy of this command's output.

### 5. Exclude lines containing a pattern

**Command**
```bash
grep -v "root" /etc/passwd
```

**Output note**

The command was executed successfully. It displayed lines that did **not** contain `root`, including the user's `kay` account entry. The complete output was not retained, so it is not reproduced here.

**Observation**

The `-v` option reverses the match selection: matching lines are excluded from the result.

### 6. Search and display line numbers without case sensitivity

**Command**
```bash
grep -in "root" /etc/passwd
```

**Retained result**

The matching entries were reported at line numbers **1** and **47**. The complete output lines were not retained for this command.

**Observation**

- `-i` makes the pattern search case-insensitive.
- `-n` displays the line number for each matching line.

### 7. Search for multiple patterns

**Command**
```bash
grep -e "daemon" -e "root" /etc/passwd
```

**Retained output excerpt**
```text
root:x:0:0:root:/root:/usr/bin/zsh
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
```

The saved terminal excerpt also began showing an `avahi` entry, but the complete output was truncated and is not reconstructed here.

**Observation**

The `-e` option allows more than one search pattern to be supplied. This command searched for lines matching either `daemon` or `root`.

### 8. Match a whole word

**Command**
```bash
grep -w "root" /etc/passwd
```

**Retained output**
```text
root:x:0:0:root:/root:/usr/bin/zsh
```

**Observation**

The `-w` option matches the pattern as a whole word. It excluded the `nm-openvpn` line, where the character sequence `root` occurs inside `chroot`.

### 9. Print only the matching text

**Command**
```bash
grep -o "root" /etc/passwd
```

**Retained output**
```text
root
root
root
root
```

**Observation**

The `-o` option prints only the part of each matching line that matches the pattern, rather than printing the entire line. The retained output shows four occurrences.

---

## Command Summary

| Command option | Purpose |
|---|---|
| No option | Print lines containing the pattern |
| `^` | Match at the beginning of a line |
| `-c` | Count matching lines |
| `-n` | Display line numbers |
| `-v` | Display lines that do not match |
| `-i` | Ignore case while matching |
| `-e` | Specify a search pattern; can be used for multiple patterns |
| `-w` | Match a whole word |
| `-o` | Print only the matching part of a line |

## Observations

- A basic `grep` search can match a pattern anywhere in a line, including inside a longer word or path.
- Anchors and matching options help narrow the search.
- `-c`, `-n`, and `-o` change the way results are displayed.
- `-v` is useful when filtering out lines containing a particular pattern.
- Searching `/etc/passwd` provided practice with real system account records.

## Troubleshooting

No command error was retained for these grep exercises. During the `-v` exercise, the learner initially said they did not know the option; after it was introduced, they ran the command successfully.

## Learning Outcome

Practised using `grep` to search system text files, narrow results with patterns and options, count matches, display line numbers, exclude matches, and extract only matching text. These skills are useful in Linux administration and authorized security work, including searching configuration files and reviewing logs.

## Not Included Yet

The next task introduced was a search using `grep -A 2`, but no terminal command or output from that task was provided in the retained record. It is therefore not documented as a completed exercise.

The `-i` option was used in the recorded `-in` command. A separate standalone `-i` exercise is not included because its exact command and output were not retained.

## Screenshot Evidence

Suggested screenshot: a terminal view showing several of the executed `grep` commands and their results, especially the comparison between basic matching, `-w`, and `-o`.

**Suggested filename:** `grep-search-options.png`  
**Suggested location:** `screenshots/grep-search-options.png`

No screenshot has been confirmed as uploaded to the repository.
