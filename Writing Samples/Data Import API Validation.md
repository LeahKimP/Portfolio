# Data Import API

| Document Information | Details |
| --- | --- |
| **Document Type** | Task-based API Guide; SOP |

## 1. Introduction


This guide shows you how to confirm the Data Import API is healthy and working after a deployment. You use the service's Swagger UI to call its endpoints, then check the database to validate the data was written.

### 1.1 Prerequisites

- Access to Swagger, or the ability to run a `base64` command to build the basic auth value if the environment uses basic auth
- Access to a CLI or terminal such as MobaXterm or PuTTY

### 1.2 Environment and Server Info

Environment and server details are on the internal network details pages for each test environment. `[Link removed]`

### 1.3 Related Documentation

1. Data Import API example requests `[Link removed]`

## 2. Health Check

This section gives you a high-level check that the Data Import API is healthy, using the developers' health endpoint.

1. **Navigate** to the non-production testing environments page.
2. **Select** the environment tab you want, then **select** the "Application Details" tab.
3. **Scroll** to the `data-import` service and **open** the Swagger URL (for example, `https://data-import.example.com/swagger-ui/index.html`).
4. **Click** the GET call in the `health-controller` section.

   `[Screenshot: Swagger health-controller GET call]`
5. **Click** the "Try it out" button on the right.
6. **Click** the "Execute" button.
7. Confirm you see a `200` response code. This means the health check passed.

   `[Screenshot: 200 response in Swagger]`

## 3. Smoke Testing

This section gives you a quick test of the Data Import API's key functions. The example adds a MAC address to a blocklist and then checks the database.

1. **Navigate** to the non-production testing environments page.
2. **Select** the environment tab you want, then **select** the "Application Details" tab.
3. **Scroll** to the `data-import` service and **open** the Swagger URL.
4. **Click** the GET or POST call you need to test.

   *Example:* the POST call for the blocklist.

   `[Screenshot: POST blocklist call in Swagger]`
5. **Click** the "Try it out" button on the right.
6. **Paste** your MAC address in the request body, in place of `"macAddress": "string"`.
7. **Click** the "Execute" button.
8. **Log in** to the database server.

   ```bash
   ssh <username>@db-server.example.com
   sudo su -
   sudo -u postgres psql
   \c import_db;
   \dt
   select * from blocklist;
   ```

9. Confirm you see the call you executed in the database.

   ```text
   import_db=# \dt
                       List of relations
    Schema |          Name           | Type  |    Owner
   --------+-------------------------+-------+-------------
    public | allowed_devices         | table | app_owner
    public | blocklist               | table | app_owner
    public | device_inventory        | table | app_owner
    public | vendor                  | table | app_owner
   (4 rows)

   import_db=# select * from blocklist;
    id | mac_address | entry_number | value
   ----+-------------+--------------+-------
   (0 rows)
   ```

   Note: The sample output is shortened to 4 tables.

## 4. Regression Testing

This section gives you more thorough testing than the smoke test. For regression testing, continue testing more endpoints on the Data Import Swagger page. Use the same "how to call" steps as in the Smoke Testing section.
