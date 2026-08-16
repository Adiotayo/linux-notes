# Linux File Permissions

## Objective

Understand how Linux controls access to files and directories using ownership and permissions.

---

## Why File Permissions Matter

Linux is a multi-user operating system. File permissions determine:

- Who can read a file
- Who can modify a file
- Who can execute a file

Proper permissions are essential for system security and are used extensively in Linux servers, Docker containers, Kubernetes nodes, and cloud environments.

---

## Permission Types

| Permission | Symbol | Value | Description |
|------------|--------|------:|-------------|
| Read | r | 4 | View the contents of a file |
| Write | w | 2 | Modify a file |
| Execute | x | 1 | Run a file as a program |

---

## Permission Groups

Linux assigns permissions to three groups.

| Group | Meaning |
|--------|---------|
| User (u) | File owner |
| Group (g) | Users in the file's group |
| Others (o) | Everyone else |

---

## Viewing Permissions

### Command

```bash
ls -l
```

### Example Output

```text
-rwxr-xr-- 1 tayo staff 256 Aug 16 script.sh
```

---

## Understanding the Output

```text
-rwxr-xr--
```

Breakdown:

| Part | Meaning |
|------|---------|
| - | Regular file |
| rwx | Owner permissions |
| r-x | Group permissions |
| r-- | Others permissions |

---

## chmod

### Description

Changes file permissions.

### Syntax

```bash
chmod [permissions] filename
```

### Numeric Method

| Number | Permission |
|--------:|------------|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 0 | --- |

Example:

```bash
chmod 755 script.sh
```

Result:

```text
Owner  : rwx
Group  : r-x
Others : r-x
```

---

## Symbolic Method

Add execute permission:

```bash
chmod +x script.sh
```

Remove write permission:

```bash
chmod -w notes.txt
```

Give the owner execute permission:

```bash
chmod u+x script.sh
```

---

## chown

Changes file ownership.

Example:

```bash
sudo chown ubuntu:developers app.py
```

---

## Common DevOps Examples

Make a deployment script executable.

```bash
chmod +x deploy.sh
```

Secure a private SSH key.

```bash
chmod 600 ~/.ssh/id_rsa
```

Allow a web server to read website files.

```bash
sudo chown -R www-data:www-data /var/www/html
```

---

## Common Mistakes

- Giving 777 permissions to everything.
- Forgetting to make shell scripts executable.
- Changing ownership of system files accidentally.
- Using sudo without understanding the impact.

---

## Interview Questions

1. What does `chmod 755` mean?
2. What is the difference between `chmod` and `chown`?
3. Why should private SSH keys have permission `600`?
4. What happens if a script does not have execute permission?

---

## Summary

Key commands:

```bash
ls -l
chmod 755 file
chmod +x script.sh
chown user:group file
```