# DHCP Scope and Prefix Manual Add and Delete CLI Commands

| Document Information | Details |
| --- | --- |
| **Document Type** | SOP |

## 1. Introduction

This page gives you a manual process to add and remove DHCP scopes and prefixes. There are three ways to run each command: the direct shell, the NRCMD (Network Registrar Command) shell, and a file-based batch. Each example uses placeholder values that you replace with your own. After you make a change, you must run the sync and reload step to keep both DHCP servers in sync and avoid failover problems.

### 1.1 Prerequisites

- Access to a terminal or CLI (for example, MobaXterm or PuTTY)

### 1.2 Environment and Server Info

Environment and server details are on the internal network details pages for each test environment. `[Links removed]`

### 1.3 Related Documentation

1. DHCP Scope/Prefix Validation `[Link removed]`

## 2. Scopes

You must attach each scope to a primary. If you do not, the scope becomes a primary.

### 2.1 Add a Scope

1. **Update** the ticket status to "In Progress."
2. **Review** the change request against the DHCP management request template.
3. **Validate** the ticket information is correct.
   1. Confirm which environment and server the ticket references.
   2. Confirm the request is valid.
4. **Create** the commands in a text editor (for example, Notepad++).
5. **Run** the commands on the first server and **add** the change command to the ticket comments.
6. **Push** the failover sync script.

   ```bash
   peer_sync.sh
   ```

   1. The script pushes all commands from the first server to the second.

      > **Warning**
      > Use this specific script to push the commands. The second server fails if you do not push the commands to it.
7. **Validate** the command and **add** the command validation to the ticket comments.
   1. Do not add screenshots for validation.
8. **Request** a peer review in the team support channel.
   1. A peer must review the request within 2 hours. If no one reviews it within 2 hours, escalate to the team lead.
9. The peer reviewer checks the commands and confirms whether they are correct.
   1. **Correct:** the reviewer leaves a comment that states, "Has been peer reviewed and moving into 'Pending Validation' status."
   2. **Incorrect or has issues:** the reviewer contacts you in the support channel, names the issue, and tells you how to fix it.
      1. Review the issue and correct it.
      2. After you correct it, request another peer review in the channel.
10. After the reviewer approves the validation, they **move** the ticket into the "Pending Validation" status.
11. The ticket closes automatically within 48 business hours.

#### 2.1.1 Add Scope Commands

```text
# Add in the NRCMD shell
scope edge02-1-pool-198.51.100.0-25 create 198.51.100.0/25 template=pool-scope primary-subnet=192.0.2.4/30
```

```text
# Syntax: what you fill in for the NRCMD shell
scope <scope-name> create <subnet> template=<template-name> primary-subnet=<primary-subnet>
```

> **Note**
> Run commands outside of the NRCMD shell with `-N <username>` and no password value. The system then prompts you for the password, which keeps it out of terminal history and posted command output.

```bash
# Add outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "scope edge02-1-pool-198.51.100.0-25 create 198.51.100.0/25 template=pool-scope primary-subnet=192.0.2.4/30"
```

```bash
# Add via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < scope_add.txt
```

File content example:

- `scope edge02-1-pool-198.51.100.0-25 create 198.51.100.0/25 template=pool-scope primary-subnet=192.0.2.4/30`
- `scope edge02-1-pool-198.51.100.128-25 create 198.51.100.128/25 template=pool-scope primary-subnet=192.0.2.4/30`
- `scope edge02-1-pool-203.0.113.0-25 create 203.0.113.0/25 template=pool-scope primary-subnet=192.0.2.4/30`

### 2.2 Delete a Scope

1. **Update** the ticket status to "In Progress."
2. **Review** the delete request and confirm it references the correct environment and server.
3. **Run** the delete request and **add** the command to the ticket comments.
4. **Push** the failover sync script.

   ```bash
   peer_sync.sh
   ```

   1. The script pushes all commands from the first server to the second.

      > **Warning**
      > Use this specific script to push the commands. The second server fails if you do not push the commands to it.
5. **Validate** the command and **add** the command validation to the ticket comments.
   1. Do not add screenshots for validation.
6. **Request** a peer review in the team support channel.
   1. A peer must review the request within 2 hours. If no one reviews it within 2 hours, escalate to the team lead.
7. The peer reviewer checks the commands and confirms whether they are correct.
   1. **Correct:** the reviewer leaves a comment that states, "Has been peer reviewed and moving into 'Pending Validation' status."
   2. **Incorrect or has issues:** the reviewer contacts you in the support channel, names the issue, and tells you how to fix it.
      1. Review the issue and correct it.
      2. After you correct it, request another peer review in the channel.
8. After the reviewer approves the validation, they **move** the ticket into the "Pending Validation" status.
9. The ticket closes automatically within 48 business hours.

> **Note**
> You can delete a scope even if it has active leases. Deletes are common during replace operations that move clients on purpose. After the delete, validate that the scope no longer appears on the server.

#### 2.2.1 Delete Scope Commands

```text
scope <scope-name> delete
```

```text
# Example of scope delete
scope edge02-1-pool-198.51.100.0-25 delete
```

```bash
# Scope delete outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "scope edge02-1-pool-198.51.100.0-25 delete"
```

```bash
# Scope delete via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < scope_delete.txt
```

File content example:

- `scope edge02-1-pool-198.51.100.0-25 delete`
- `scope edge02-1-pool-198.51.100.128-25 delete`
- `scope edge02-1-pool-203.0.113.0-25 delete`

## 3. Prefix

A link must exist before you add a prefix. You must attach every prefix to a link.

### 3.1 Links (Prerequisite)

Create the link first, then add the prefix to it. Use these commands to create or delete a link.

#### 3.1.1 Link Create Commands

```text
# Link create in the NRCMD shell
link <link-name> create
link seg-a1 create
```

```bash
# Link create outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "link seg-a1 create"
```

```bash
# Link create via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < link_add.txt
```

File content example:

- `link seg-a1 create`
- `link seg-a2 create`
- `link seg-a3 create`

#### 3.1.2 Link Delete Commands

```text
# Link delete in the NRCMD shell
link <link-name> delete
link seg-a1 delete
```

```bash
# Link delete outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "link seg-a1 delete"
```

```bash
# Link delete via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < link_delete.txt
```

File content example:

- `link seg-a1 delete`
- `link seg-a2 delete`
- `link seg-a3 delete`

### 3.2 Add a Prefix

1. **Update** the ticket status to "In Progress."
2. **Review** the change request against the DHCP management request template.
3. **Validate** the ticket information is correct.
   1. Confirm which environment and server the ticket references.
   2. Confirm the request is valid.
   3. Confirm the link exists before you add the prefix.
4. **Create** the commands in a text editor (for example, Notepad++).
5. **Run** the commands on the first server and **add** the change command to the ticket comments.
6. **Push** the failover sync script.

   ```bash
   peer_sync.sh
   ```

   1. The script pushes all commands from the first server to the second.

      > **Warning**
      > Use this specific script to push the commands. The second server fails if you do not push the commands to it.
7. **Validate** the command and **add** the command validation to the ticket comments.
   1. Do not add screenshots for validation.
8. **Request** a peer review in the team support channel.
   1. A peer must review the request within 2 hours. If no one reviews it within 2 hours, escalate to the team lead.
9. The peer reviewer checks the commands and confirms whether they are correct.
   1. **Correct:** the reviewer leaves a comment that states, "Has been peer reviewed and moving into 'Pending Validation' status."
   2. **Incorrect or has issues:** the reviewer contacts you in the support channel, names the issue, and tells you how to fix it.
      1. Review the issue and correct it.
      2. After you correct it, request another peer review in the channel.
10. After the reviewer approves the validation, they **move** the ticket into the "Pending Validation" status.
11. The ticket closes automatically within 48 business hours.

#### 3.2.1 Add Prefix Commands

```text
# Add in the NRCMD shell
prefix <prefix-name> create <prefix> link=<link-name> template=<template-name>
```

```text
# Example
prefix seg-a1-pfx-2001:db8:0:1::-64 create 2001:db8:0:1::/64 link=seg-a1 template=pool-prefix
```

```bash
# Add outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "prefix seg-a1-pfx-2001:db8:0:1::-64 create 2001:db8:0:1::/64 link=seg-a1 template=pool-prefix"
```

```bash
# Add via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < prefix_add.txt
```

File content example:

- `prefix seg-a1-pfx-2001:db8:0:1::-64 create 2001:db8:0:1::/64 link=seg-a1 template=pool-prefix`
- `prefix seg-a1-pfx-2001:db8:1:1::-64 create 2001:db8:1:1::/64 link=seg-a1 template=pool-prefix`
- `prefix seg-a1-pfx-2001:db8:2:1::-64 create 2001:db8:2:1::/64 link=seg-a1 template=pool-prefix`

### 3.3 Delete a Prefix

1. **Update** the ticket status to "In Progress."
2. **Review** the delete request and confirm it references the correct environment and server.
3. **Run** the delete request and **add** the command to the ticket comments.
4. **Push** the failover sync script.

   ```bash
   peer_sync.sh
   ```

   1. The script pushes all commands from the first server to the second.

      > **Warning**
      > Use this specific script to push the commands. The second server fails if you do not push the commands to it.
5. **Validate** the command and **add** the command validation to the ticket comments.
   1. Do not add screenshots for validation.
6. **Request** a peer review in the team support channel.
   1. A peer must review the request within 2 hours. If no one reviews it within 2 hours, escalate to the team lead.
7. The peer reviewer checks the commands and confirms whether they are correct.
   1. **Correct:** the reviewer leaves a comment that states, "Has been peer reviewed and moving into 'Pending Validation' status."
   2. **Incorrect or has issues:** the reviewer contacts you in the support channel, names the issue, and tells you how to fix it.
      1. Review the issue and correct it.
      2. After you correct it, request another peer review in the channel.
8. After the reviewer approves the validation, they **move** the ticket into the "Pending Validation" status.
9. The ticket closes automatically within 48 business hours.

> **Note**
> You can delete a prefix even if it has active leases. Deletes are common during replace operations that move clients on purpose. After the delete, validate that the prefix no longer appears on the server.

#### 3.3.1 Delete Prefix Commands

```text
prefix <prefix-name> delete
```

```text
# Example of prefix delete
prefix seg-a1-pfx-2001:db8:0:1::-64 delete
```

```bash
# Prefix delete outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> "prefix seg-a1-pfx-2001:db8:0:1::-64 delete"
```

```bash
# Prefix delete via file outside of the NRCMD shell
/opt/nwreg2/local/usrbin/nrcmd -N <username> -b < prefix_delete.txt
```

File content example:

- `prefix seg-a1-pfx-2001:db8:0:1::-64 delete`
- `prefix seg-a1-pfx-2001:db8:1:1::-64 delete`
- `prefix seg-a1-pfx-2001:db8:2:1::-64 delete`
