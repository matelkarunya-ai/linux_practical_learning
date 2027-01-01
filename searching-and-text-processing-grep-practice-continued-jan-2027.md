# Module 5: Searching and Text Processing
## Continued Practical Exercise Log: grep and Regular Expressions

**Environment:** Kali Linux  
**Practice dates:** 30 December 2026, 31 December 2026, and 2 January 2027  
**Module:** Searching and Text Processing  
**Target file:** `/etc/passwd` and `/var/log`

This document records the later `grep` exercises from the practice sessions. Commands are included where they were retained in the exercise history. Terminal output is reproduced only when it was available. Missing or truncated output has not been recreated.

---

## Objective

Practise recursive text searching, basic regular-expression patterns, character classes, anchors, extended regular expressions, grouping, alternation, and username-field boundaries.

## Concept

`grep` searches text for lines matching a pattern. Regular expressions make it possible to describe more specific patterns, such as a character at a particular position or a username that contains digits.

The `/etc/passwd` file stores local account information. Each line contains colon-separated fields, and the username is the first field. A colon in a pattern can therefore be used to stop a match at the end of the username field.

---

## Exercise 7: Recursive search in log files

**Practice date:** 30 December 2026

### Command used

```bash
grep -inr  "root"'.log' /var/log
```

### Output and observations

The command displayed `Permission denied` errors for protected paths and files, including:

- `/var/log/private`
- `/var/log/mosquitto`
- `/var/log/speech-dispatcher`
- `/var/log/boot.log`
- `/var/log/boot.log.3`

The saved terminal transcript was truncated. The complete error list and any matching lines are not available, so they are not reproduced here.

### Command explanation

| Part | Purpose |
|---|---|
| `grep` | Searches text for a pattern |
| `-i` | Ignores letter case |
| `-n` | Displays line numbers |
| `-r` | Searches recursively through directories |
| `"root"'.log'` | The pattern as entered in the terminal |
| `/var/log` | Directory being searched |

### Troubleshooting and learning

The permission errors indicate that the current user could not read some log files or directories. They do not mean that `grep` itself is broken. Recursive log searches may encounter files restricted to root or specific system groups.

**Evidence note:** The command is preserved exactly as entered, including its quoting. It has not been silently corrected.

---

## Exercise 8: Match a pattern containing a colon and a character

**Practice date:** 31 December 2026

### Command used

```bash
grep -ni :.y /etc/passwd
```

### Retained output excerpt

```text
4:sys:x:3:3:sys:/dev:/usr/sbin/nologin
5:sync:x:4:65534:sync:/bin:/bin/sync
19:systemd-network:x:997:997:systemd Network Management:/:/usr/sbin/nologin
22:systemd-coredump:x... (transcript truncated)
```

### Command explanation

- `-n` displays the matching line number.
- `-i` makes the search case-insensitive.
- `:.y` is the pattern entered. The dot (`.`) is a regular-expression wildcard that matches one character.

### Observation

The command searched the file for the supplied pattern and returned matching account records. The transcript was truncated, so only the visible excerpt is documented.

---

## Exercise 9: Match a username pattern using a negated character class

**Practice date:** 31 December 2026

### Command used

```bash
grep -ni ^[^srb]..: /etc/passwd
```

### Retained output

```text
7:man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
16:irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
21:tss:x:988:988:tss user for tpm2:/:/usr/sbin/nologin
```

### Command explanation

- `-n` displays line numbers.
- `-i` ignores case.
- `^` anchors the pattern to the beginning of a line.
- `[^srb]` matches one character other than `s`, `r`, or `b`.
- `..` matches any two characters.
- `:` marks the end of the username field in `/etc/passwd`.

### Observation

The pattern checks the first three characters of a line and then requires a colon. This keeps the match within the username field rather than continuing into later account fields.

---

## Exercises 47–50: Advanced extended regular expressions

**Practice date:** 2 January 2027

These exercises practised more complex username patterns using `grep -E`. The commands were shared, but final terminal outputs were not provided. Therefore, this section documents the patterns and learning, not verified account matches.

### Commands used

**Exercise 47**
```bash
grep -niE '^[a-m][^:]*[0-9][^:]*:' /etc/passwd
```

**Exercise 48**
```bash
grep -niE '^(s|m)[^:]*_[^:]*[0-9]:' /etc/passwd
```

**Exercise 49**
```bash
grep -niE '^(a|b|c)[^:]*(_[^:]*[0-9]|[0-9][^:]*_):' /etc/passwd
```

**Exercise 50**
```bash
grep -niE '^(s|m|d)[^:]*((|-)[^:]*[0-9]|[0-9][^:]*(-|)):' /etc/passwd
```

### Concepts practised

- `-E` enables extended regular-expression syntax.
- `^` anchors a pattern to the beginning of a line.
- Character ranges such as `[a-m]` match one character from a range.
- Character classes such as `[0-9]` match a digit.
- Parentheses group parts of a pattern.
- The `|` operator represents alternatives.
- The colon boundary helps restrict a pattern to the username field.
- Quantifiers such as `*` and `+` control how many characters may occur.

### Learning outcome

Practised combining anchors, character classes, grouping, alternation, and field boundaries to build more selective search patterns. The exercise history records the final constructions as logically correct, but actual matching results were not verified because output was not supplied.

---

## Exercise 51: Five-pattern grep assessment

**Practice date:** 2 January 2027

### Commands submitted

```bash
grep -n '^s..d' /etc/passwd
grep -nE '^[0-9]:' /etc/passwd
grep -nE '^(a|b|c)...(d|n):' /etc/passwd
grep -nE '^(m|s)[0-9][0-9]:' /etc/passwd
grep -nE '^[a-z]([A-Z][0-9]|[0-9]*[A-Z]):' /etc/passwd
```

### Assessment result

**Strict result: 4 out of 5 patterns correct.**

- **Pattern 1 needs revision.** `^s..d` does not guarantee that the username contains exactly four characters because it does not require a colon immediately after `d`. A field boundary is needed after the fourth character.
- **Patterns 2–5** were evaluated as logically correct for their assigned pattern requirements.

### Output and evidence

The commands were submitted, but final terminal outputs were not pasted. No matching account names or match counts are claimed.

### Learning outcome

This assessment reinforced the importance of checking the end of a field, not just the beginning of a pattern. A pattern can match the beginning of a longer username unless the username boundary is explicitly included.

---

## Overall observations

1. Recursive searches can encounter permission restrictions when they reach protected system logs.
2. The `^` anchor matches from the beginning of a line.
3. A dot (`.`) is a wildcard for one character in a regular expression.
4. Negated character classes, such as `[^srb]`, exclude specified characters.
5. Extended regular expressions support grouping and alternation.
6. In `/etc/passwd`, the colon is a useful boundary when a search should apply only to the username field.
7. A logically correct pattern does not prove that a matching account exists. The terminal output is needed to verify actual matches.

## Screenshot evidence

No screenshots for these later exercises were confirmed in the supplied practice record.

If screenshots are added later, store only genuine terminal captures in a relevant screenshots folder. Suggested filenames:

- `grep-recursive-var-log-permission-errors.png`
- `grep-pattern-search-passwd-dec-31.png`
- `grep-advanced-regex-practice-jan-02.png`

Do not add image links until the screenshots have actually been saved in the repository.
