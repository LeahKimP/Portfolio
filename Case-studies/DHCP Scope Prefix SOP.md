# Standardizing High-Risk DHCP Scope & Prefix Changes

**Domain:** Telecommunications / Network Infrastructure  
**Document Type:** Standard Operating Procedure (SOP) & CLI Reference  
**Audience:** Network operations engineers, lab support teams, and peer reviewers  
**Sample:** [View the sanitized DHCP Scope & Prefix SOP →](DHCP Scope Prefix CLI Job Aid.md)

## Problem
Manual IPv4 scope and IPv6 prefix changes across dual DHCP servers carry significant outage risk. Without clear command dependencies, failover sync enforcement, and credential-handling rules, operators can leave servers out of sync, expose passwords in shell history, or stall change tickets waiting on inconsistent peer reviews.

## Approach & Editorial Decisions
* **Documented all three execution modes:** Provided copy-pasteable syntax for the interactive `nrcmd` shell, single-line CLI execution, and file-based batch operations (`-b`) using reserved documentation IP blocks (`198.51.100.0/25`, `192.0.2.4/30`, `2001:db8::/64`).
* **Surfaced dependency rules upfront:** Placed prerequisite constraints before the commands—attaching every scope to a primary subnet, creating links before prefixes, and clarifying safe deletes during replace operations.
* **Baked governance and security into the workflow:**
  * Mandated running `peer_sync.sh` after every change with a prominent warning explaining the failover consequence if skipped.
  * Instructed operators to pass `-N <username>` without inline passwords so credentials stay out of terminal history and ticket logs.
  * Embedded ticket lifecycle controls directly in the procedure: text-only validation (no screenshots), a **2-hour peer-review SLA** with team-lead escalation, standardized approval wording, and 48-business-hour auto-close expectations.

## Deliverable Highlights
* End-to-end **Add/Delete Scope** and **Add/Delete Prefix** ticket workflows
* Prerequisite **Link Create/Delete** CLI and batch-file templates
* Peer-review approval/rejection loop and failover sync checklist

## Outcome
* Standardized change-ticket evidence and peer-review handoffs across dual-server DHCP operations, reducing `[out-of-sync failover issues / review rework]` by `[X%]`. *(Replace with your verified metric or qualitative note.)*
