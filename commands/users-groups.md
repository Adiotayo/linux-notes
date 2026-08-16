# Linux Users and Groups

## Objective

Understand how Linux identifies users, manages groups, and controls access to system resources. This knowledge is essential for administering secure Linux servers and production DevOps environments.

---

# Why Users and Groups Matter

Linux is a multi-user operating system where every process and file belongs to a user and a group.

This design allows administrators to:

- Isolate users from one another
- Protect sensitive files
- Delegate administrative tasks safely
- Control access to shared resources
- Improve overall system security

Without users and groups, every user would have unrestricted access to the system.

---

# Core Concepts

## User

A user represents an individual or service that can log into the operating system.

Examples:

- root
- ubuntu
- nginx
- jenkins

Every user has a unique User ID (UID).

---

## Group

A group is a collection of users who share the same permissions.

Example:

```
Developers
├── Alice
├── Bob
└── Charlie
```

Instead of assigning permissions to every individual, Linux allows permissions to be assigned once to the group.

Every group has a Group ID (GID).

---

## Root User

The **root** account has unrestricted access to the entire operating system.

Examples of root privileges:

- Install software
- Delete any file
- Create users
- Stop system services
- Modify network configuration

Because of its power, the root account should be used carefully.

---

## Sudo

Rather than logging in directly as root, administrators normally use:

```bash
sudo command
```

This temporarily grants administrator privileges for a single command.

Example:

```bash
sudo apt update
```

This is considered a security best practice.

---

# Essential Commands

| Command | Purpose |
|----------|---------|
| whoami | Display current user |
| id | Show UID, GID and groups |
| groups | List user groups |
| sudo | Run command as administrator |
| su | Switch user |
| passwd | Change password |

---

# Example

Current user

```bash
whoami
```

Output

```text
tayoadio
```

---

User information

```bash
id
```

Output

```text
uid=501(tayoadio)
gid=20(staff)
groups=20(staff),61(localaccounts)
```

---

# Real Production Scenarios

## Scenario 1 – Jenkins Deployment

A Jenkins server needs permission to deploy an application.

Instead of giving Jenkins full administrator access, it is granted only the permissions required to deploy the application.

This follows the Principle of Least Privilege and reduces security risks.

---

## Scenario 2 – Docker Access

A developer installs Docker but cannot run:

```bash
docker ps
```

Output:

```text
permission denied while trying to connect to the Docker daemon
```

Investigation:

The user is not a member of the Docker group.

Resolution:

```bash
sudo usermod -aG docker username
```

The user logs out and back in before retrying the command.

---

## Scenario 3 – Shared Deployment Folder

A development team shares a deployment directory.

Instead of assigning permissions to each user individually, the directory ownership is assigned to a deployment group so every authorized engineer has the correct access.