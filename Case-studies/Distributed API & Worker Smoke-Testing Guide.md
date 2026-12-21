# End-to-End Smoke Testing for a Distributed Throughput Test API

**Domain:** Telecommunications / Backend API & Distributed Systems  
**Document Type:** Task-Based API Guide & Validation SOP  
**Audience:** System Engineers  
**Sample:** [View the sanitized Bulk Throughput Test API Guide →](https://github.com/LeahKimP/Portfolio/blob/main/Writing%20Samples/Bulk%20Throughput%20Test%20API%2C%20Scheduler%2C%20and%20Device%20Worker.md)


## Problem
Validating bulk throughput testing requires coordinating three interdependent components—a **Throughput Test API**, a **Scheduler**, and a **Device Worker** reporting to a database and Kafka—plus prerequisite checks across an internal management app and ACS. Engineers lacked a single, linear runbook to confirm auth, device eligibility, scheduling, cleanup, and worker logs without chasing tribal knowledge.

## Approach & Editorial Decisions
* **Separated orientation from execution:** Opened with a 3-part component overview and a compact prerequisites list (`base64`, terminal access, password manager, ACS) before diving into `curl` commands.
* **Structured tasks in real operational order:**
  1. Generate a `base64` Basic Auth string and exchange it for a temporary Bearer token (with an explicit note on token expiration).
  2. Check whether the cable modem MAC address (`00:00:5E:00:53:01`) is already scheduled via `GET`.
  3. Verify all four eligibility rules across the management UI and ACS (IPv6 address, residential service type, `throughput-test` + `iperf` firmware tags, green manageable status).
  4. Schedule a 3-day test window via `POST`, delete optional test schedules via `DELETE`, and confirm Upload/Download timestamps in Splunk.
* **Prevented false-positive failures:** Added concise inline notes explaining why tokens expire and why the sample `POST` sets `duration_days: 3`.

## Deliverable Highlights
* Complete `curl` lifecycle: `POST /v1/auth/token`, `GET`/`POST`/`DELETE` `/v1/throughput-tests/schedules`
* Cross-tool **Device Eligibility Checklist** (Management App + Device Catalog + ACS)
* **Splunk Log Verification** step for confirming Scheduler and Device Worker completion

## Outcome
* Replaced fragmented cross-system verification with a single repeatable smoke-test guide, helping 11 engineers confirm API and worker health in 20 minutes.
