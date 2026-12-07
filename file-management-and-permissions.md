# Linux File Management and Permissions

## 1. Overview

This practical exercise focuses on developing basic Linux command-line skills using Kali Linux.

The objective was to understand file and directory management, searching, file permissions, and output redirection through hands-on practice.

**Environment:** Kali Linux  
**Category:** Linux Fundamentals  
**Focus:** File Management and Permissions

---

## 2. Exercises Performed

### Exercise 1: Creating Directories

**Objective:** Create a main directory with multiple subdirectories.

**Concepts learned:**
- Creating directories.
- Creating nested directory structures.
- Understanding parent and child directories.

**Result:** Created a directory structure containing Users, Reports, and Logs.

### Exercise 2: Creating Multiple Files

**Objective:** Create five text files inside the Reports directory.

**Concepts learned:**
- Creating empty files.
- Using filename patterns.
- Managing multiple files.

**Result:** Created five report files successfully.

### Exercise 3: Writing Data into Files

**Objective:** Add different information to the text files.

**Concepts learned:**
- Writing text into files.
- Using output redirection.
- Understanding file contents.

**Result:** Practised adding information to text files.

### Exercise 4: Searching Text Using Grep

**Objective:** Search for a particular word across multiple text files.

**Concepts learned:**
- Searching file contents.
- Using grep.
- Searching across multiple files and directories.

**Result:** Practised locating specific text within files.

### Exercise 5: Displaying Selected Lines

**Objective:** Display only the first three lines of a text file.

**Concepts learned:**
- Viewing selected portions of files.
- Understanding the use of head.

**Result:** Practised displaying selected lines instead of the entire file.

### Exercise 6: Copying Files

**Objective:** Copy a report file from the Reports directory into the Logs directory.

**Concepts learned:**
- Copying files.
- Working with source and destination paths.
- Managing files across directories.

**Result:** Practised copying files between directories.

### Exercise 7: Renaming Files

**Objective:** Rename a report file to linux_permissions.txt.

**Concepts learned:**
- Renaming files.
- Moving files.
- Understanding file paths.

**Result:** Practised renaming a file.

### Exercise 8: Changing File Permissions

**Objective:** Set the permissions of report3.txt to 644.

**Concepts learned:**
- Understanding Linux file permissions.
- Owner, group, and others.
- Numeric permission representation.
- Using chmod.

**Permission breakdown:**

| Category | Permission | Numeric value |
|---|---|---|
| Owner | Read + Write | 6 |
| Group | Read | 4 |
| Others | Read | 4 |

**Result:** Learned how Linux controls access to files through permissions.

### Exercise 9: Finding Files

**Objective:** Locate all text files inside the practice directory and its subdirectories.

**Concepts learned:**
- Using find.
- Searching by filename.
- Using filename patterns.
- Understanding relative paths.

**Result:** Located text files in the Reports and Logs directories.

### Exercise 10: Output Redirection

**Objective:** Save the list of text files into a separate file named file_list.txt.

**Concepts learned:**
- Output redirection.
- Using the greater-than operator.
- Saving command output into files.
- Verifying saved results.

**Observation:** The output also included file_list.txt because the file existed when the search ran.

**Result:** Successfully saved and inspected the search results.

---

## 3. Troubleshooting and Lessons Learned

During practice, I encountered a few errors that helped me understand Linux better.

| Problem | What I learned |
|---|---|
| Incorrect file path | Relative paths depend on the current working directory. |
| Confusion between grep and find | grep searches file contents, while find locates files and directories.
| The `-name` option searches using filename patterns. |
| Wildcard expansion | Quotation marks prevent the shell from expanding a wildcard before the command receives it. |
| File permissions | Numeric permissions represent read, write, and execute access. |

---

## 4. Skills Practised

- Directory management
- File creation and editing
- Text searching
- File copying and renaming
- Linux permissions
- File searching
- Output redirection
- Basic troubleshooting

## 5. Learning Outcome

These exercises helped me develop practical familiarity with the Linux command line.

I also learned how to investigate errors, understand command behaviour, and verify the results of my operations.

This practical work is part of my ongoing preparation for Offensive Security and Penetration Testing.
