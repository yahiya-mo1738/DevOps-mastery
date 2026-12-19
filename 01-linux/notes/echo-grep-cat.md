# Lesson 16 — echo, grep, cat and Creating Files

## 1. What I learned

This lesson covered how to create, modify, read and search text files directly from the Linux terminal.

These commands are important in DevOps because engineers frequently work with Linux servers remotely through SSH, where they may not have a graphical interface.

## 2. The `echo` command

`echo` displays text in the terminal. It can also write text into files using output redirection.

**Example:**

```bash
echo "Hello World"
```

Output:

```text
Hello World
```

To write text into a file:

```bash
echo "Hello World" > file.txt
```

The `>` symbol redirects the output into `file.txt`.

**Important:** `>` overwrites the file's existing contents. If the file doesn't exist, it creates it.

## 3. The `cat` command

`cat` displays the contents of a file.

**Example:**

```bash
cat file.txt
```

Output:

```text
Hello World
```

This allows us to read a text file without opening a graphical text editor.

## 4. Appending text using `>>`

To add text without deleting existing content, use `>>`.

**Example:**

```bash
echo "test" >> file.txt
```

Now running:

```bash
cat file.txt
```

Displays:

```text
Hello World
test
```

### Difference between `>` and `>>`

| Symbol | Function |
|---|---|
| `>` | Overwrites existing file contents |
| `>>` | Appends new content to the end |

This distinction is important because using `>` accidentally can erase existing information.

## 5. The `grep` command

`grep` searches for matching patterns or text within files.

**Example:**

```bash
grep "Hello" file.txt
```

Output:

```text
Hello World
```

Only the line containing the matching text is displayed.

The line containing `test` isn't displayed because it doesn't contain `Hello`.

**Key point:** `grep` helps find information quickly, especially in large files and logs.

## 6. The `man` command

The `man` command opens the manual for a Linux command.

**Example:**

```bash
man grep
```

The manual explains how the command works, including its options and arguments.

Press `q` to exit the manual.

## 7. Other useful terminal features

- `cd` — Changes directory.
- `cd ~` — Returns to the current user's home directory.
- **Tab** — Autocompletes file and directory names.
- **Up arrow** — Recalls previously executed commands.

## 8. Why this matters in DevOps

The instructor explained that DevOps engineers commonly work with remote Linux servers, including AWS EC2 instances.

These commands help with:

- Reading configuration files.
- Finding errors in logs.
- Creating files from the terminal.
- Appending information without overwriting existing data.
- Troubleshooting remote servers through SSH.

## 9. Practical exercises

Try these commands in Ubuntu:

```bash
cd ~
touch practice.txt
echo "Learning Linux" > practice.txt
echo "Learning DevOps" >> practice.txt
cat practice.txt
grep "DevOps" practice.txt
man grep
```

**Expected output from `cat`:**

```text
Learning Linux
Learning DevOps
```

**Expected output from `grep`:**

```text
Learning DevOps
```

## 10. My key takeaways

1. `echo` prints text or writes text to files.
2. `cat` displays file contents.
3. `grep` searches for matching text.
4. `>` overwrites file contents.
5. `>>` appends content without deleting existing text.
6. `man` provides documentation for Linux commands.

Understanding these basics will make it easier to work with Linux servers and troubleshoot problems in future DevOps projects.
