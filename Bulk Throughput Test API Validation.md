# Validation Guide: Smoke Testing Bulk Throughput Test API, Scheduler, and Throughput Worker

| Document Information | Details |
| --- | --- |
| **Document Type** | REST API validation guide (token auth, GET, POST, DELETE) |

## 1. Introduction

This page covers validation for three related components:

1. **Throughput Test API.** A list of API endpoints that manage schedule requests for devices. The bulk worker runs those tests programmatically, and the API exposes the test schedules and jobs back to a calling system.
2. **Throughput Test Scheduler.** This service chooses devices based on their schedules and distributes the tests within each test window.
3. **Throughput Worker.** This service picks up the devices scheduled in the `test_jobs` table, works them, and reports results to the database and to Kafka.

### 1.1 Prerequisites

- Access to the team password managerC
- Access to a locally installed terminal (for example, MobaXterm or PuTTY)
- Ability to run a `base64` command to get the basic auth value and token
- Access to the management application
- Access to the device management system

### 1.2 Environment and Server Info

Environment and server details are on the internal network details pages for each test environment. `[Links removed]`

### 1.3 Related Documentation

1. Throughput Test Bulk Schedule Orchestrator overview `[Link removed]`
2. Device information pages for each test environment `[Links removed]`


## 3. Smoke Testing

This section gives you a quick test of the key functions of the three components.

### 3.1 Throughput Test API

#### 3.1.1 Obtain a Username, Password, and Temporary Token

1. **Navigate** to the team password manager and **search** for "throughput-test." You see usernames similar to `service-example-user`.
2. **Copy** the username and password you need.
3. **Open** your terminal and **log in** to the management server.
4. **Replace** the placeholder text with the username and password you copied. This command turns them into a base64 string.

   ```bash
   echo -n "<username>:<password>" | base64
   ```

   ```bash
   # Example
   echo -n "svc-example-worker:<password>" | base64
   ```
5. **Copy** the string of letters and numbers the command returns.
6. **Run** this call to generate the temporary token.

   ```bash
   # Replace <base64-string> with the text you copied in step 5
   curl --location --request POST 'https://app.example.com/v1/auth/token' \
   --header 'Authorization: Basic <base64-string>'
   ```
7. **Copy** the temporary token from the response and **save** it in a notepad. You need it in the next section.

   > **Note**
   > Tokens expire. If a call fails, repeat these steps to generate a new token.

#### 3.1.2 Schedule a Device

##### Confirm whether your device is already scheduled

1. **Navigate** to the device information page for your environment.
2. **Copy** the MAC address of your device from the CM (cable modem) column (for example, `00:00:5E:00:53:01`).
3. **Run** this GET call with your token to return all scheduled devices.

   ```bash
   curl --location 'https://app.example.com/v1/throughput-tests/schedules' \
   --header 'Authorization: Bearer <token>' | jq .
   ```
4. **Look** for your MAC address in the results to check whether the device is already scheduled.

##### Confirm your device meets the requirements to schedule it

Your device must meet these requirements to be manageable:

- The device has an IPv6 address
- The device is provisioned for a residential service type
- The device firmware has the `throughput-test` and `iperf` tags
- The device is manageable in the ACS

1. **Log in** to the application for your environment.
2. **Click** the "Utilities" drop-down and **select** "Throughput Lookup."
3. **Paste** the MAC address you copied from the device information page.
4. **Click** the "Submit" button.
5. On the "Profile" tab, confirm the result returns an IPv6 address.
6. **Click** the "Profile Info" tab and look at the "Device Type Details" row.
7. Confirm the row shows a residential service type.
8. **Copy** the model number and the firmware version, and **save** them in a notepad.
9. **Click** the "Device Sort" drop-down on the left side and **select** "All Data Board."
10. **Paste** the model number and **click** the "Search" button.
11. **Click** the "Show Firmware" button on the right.
12. **Press** Ctrl+F (Cmd+F on Mac) and **search** for the firmware version.
13. When you find the firmware version, **click** the tag icon and look for the `throughput-test` and `iperf` tags.
14. **Log in** to the ACS for your environment.
15. **Paste** the MAC address in the "Device Serial #" field and **click** the "Search" button.
16. **Click** the MAC address that displays in the "Device Serial #" column.
17. Confirm you see a green indicator. It means the device is manageable.

#### 3.1.3 Schedule Your Device

1. **Run** this POST call with your temporary token and MAC address. **Update** the `requested_by` line.

   ```bash
   curl --location 'https://app.example.com/v1/throughput-tests/schedules' \
   --header 'Content-Type: application/json' \
   --header 'Authorization: Bearer <token>' \
   --data '{
     "device_mac": "<mac-address>",
     "time_windows": [{"begin_hour": 12, "end_hour": 23, "test_count": 3}],
     "tz": "mst",
     "headend": "<headend-name>",
     "node": "unknown",
     "service_group": "unknown",
     "duration_days": 3,
     "requested_by": "<your-username>"
   }'
   ```

   > **Note**
   > This call sets the device schedule to end after 3 days. It is meant for testing general function.

#### 3.1.4 Delete a Scheduled Device

This call is optional. Use it if you need to delete a scheduled device.

1. **Run** this call with your temporary token and MAC address.

   ```bash
   curl --location --request DELETE 'https://app.example.com/v1/throughput-tests/schedules/<mac-address>' \
   --header 'Authorization: Bearer <token>'
   ```

### 3.2 Throughput Test Scheduler and Device Worker

**Paste** the MAC address in the Splunk dashboard linked below. Check the most recent timestamps in the Device Worker Logs for both Upload and Download completion. If you do not see both Upload and Download messages, you need to troubleshoot further.

If the application has any errors, you see them in the "All Additional Log" section.

Dashboard that confirms the Scheduler and Device Worker work as expected: `[Link removed]`

