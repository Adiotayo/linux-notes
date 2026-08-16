# Linux Navigation Commands

## Objective

Learn how to move around the Linux file system efficiently.

---

## pwd

### Description

Displays the full path of the current working directory.

### Syntax

```bash
pwd
```

### Example

```bash
pwd
```

### Example Output

```text
/Users/tayoadio/github-portfolio/linux-notes
```

### When to Use

Use this command whenever you want to know your current location in the filesystem.

---

## ls

### Description

Lists files and directories.

### Syntax

```bash
ls
```

### Common Options

| Command | Description |
|---------|-------------|
| ls | List files |
| ls -l | Long format |
| ls -a | Show hidden files |
| ls -lh | Human-readable sizes |
| ls -la | Long format including hidden files |

### Example

```bash
ls -la
```

---

## cd

### Description

Changes the current directory.

### Examples

```bash
cd Documents
```

```bash
cd ..
```

```bash
cd ~
```

```bash
cd /
```

### Notes

- `..` → Parent directory
- `~` → Home directory
- `/` → Root directory

---

## Summary

These are the three navigation commands every Linux administrator uses daily:

- pwd
- ls
- cd