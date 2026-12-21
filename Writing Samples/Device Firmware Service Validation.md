# Device Firmware Service

| Document Information | Details |
| --- | --- |
| **Document Type** | SOP; Information Architecture (Service Flow Diagram) |

## 1. Introduction

This document outlines the process to validate the Device Firmware Service (DFS). DFS mainly upgrades firmware on certain devices on boot, when DHCP and TFTP transactions are processed.

The diagram below shows what DFS interacts with. Keep these interactions in mind during validation.

```plantuml
@startuml DFS Flow
   title Device Firmware Service (DFS) Flow

   skinparam shadowing false
   skinparam component {
     BackgroundColor #F5F9FF
     BorderColor #2C6FB5
   }
   skinparam database {
     BackgroundColor #FFF7E6
     BorderColor #B5822C
   }
   skinparam queue {
     BackgroundColor #F0FFF0
     BorderColor #2CB55A
   }

   component "DFS (Device Firmware Service)" as DFS
   queue "Kafka" as KAFKA
   component "DFS Worker" as WORKER
   component "Device Telemetry Service" as TELEMETRY
   queue "Management App RabbitMQ" as APP_MQ
   component "Management App Workers" as APP_WORKERS
   database "Distributed SQL Database" as DB
   node "Network -> Head-end -> Modem/ONU" as DEV

   DFS   --> KAFKA : (1) publish firmware / SNMP reset events
   KAFKA --> WORKER   : (2) DFS worker consumes
   WORKER   --> TELEMETRY : (3) initiate reset / upgrade
   TELEMETRY --> APP_MQ  : (4) write message to RabbitMQ
   APP_MQ  --> APP_WORKERS    : (5) workers consume
   APP_WORKERS    --> DEV   : (6) SNMP action to device
   APP_WORKERS    --> DB    : (7) write results
   TELEMETRY --> DB    : (8) telemetry service consumes results
   WORKER   --> KAFKA : (9) DFS worker publishes results
   KAFKA --> DFS   : (10) DFS consumes results

   @enduml
```

### 1.1 Prerequisites

- Access to DFS
- Access to the page with device information for the environment
- Access to the management application and the telemetry service
- Access to Splunk
- Access to the network query tool
- Access to a locally installed terminal (for example, MobaXterm or PuTTY)

### 1.2 Environment and Server Info

Environment and server details are on the internal network details pages for each test environment. `[Links removed]`

### 1.3 Related Documentation

1. DFS Overview `[Link removed]`
2. DFS Deployment `[Link removed]`
3. DFS Health Check `[Link removed]`

## 2. Health Check

Compare the graphs below over time, ideally against the same day of the week in prior weeks. A graph's time span changes its granularity. For example, a 15-minute view shows data in 1-minute increments, while a 24-hour view shows hourly increments.

### 2.1 Overview Dashboard

Review the DFS health check overview for a high-level summary before you work through the dashboard below. `[Link removed]`

### 2.2 Check Service Status

Each DFS component reports a status if debug logging is set in the YAML file (`level=DEBUG`).

1. **Log in** to Splunk.
2. **Navigate** to the DFS Health Dashboard. `[Link removed]`
3. **Review** the first panel. Nothing should return if DFS is healthy.

### 2.3 Errors Through Datadog

This section helps you find unexpected errors that do not appear in the logs.

1. **Log in** to Datadog.
2. **Click** APM, then Traces.
3. **Clear** all filters.
4. **Filter** by:
  - `service:dfs-streams`
  - `env:<environment>` (update if needed)
  - `-status:ok` (this filters out OK, so only errors show)
5. **Review** any errors that occur after the deployment.

### 2.4 Health Dashboard

1. **Log in** to Splunk.
2. **Navigate** to the DFS Health Dashboard. `[Link removed]`
3. **Select** the environment you want.
4. **Look** for notable changes in behavior after the deployment, and for red panels that indicate an issue.

## 3. Regression Testing

This section gives you a high-level test of the key functions of DFS.

### 3.1 Upgrading a Device

This test validates the firmware update function of DFS.

1. **Select** a coax cable modem from the device information page.
2. **Provision** the modem for residential internet only.
3. **Log in** to the management application.
4. **Navigate** to the device catalog in the management application.
5. **Search** for the model of the selected device.
6. **Click** the edit icon and **scroll** to the bottom of the firmware section.
7. **Identify** the current default firmware version for that model.
8. **Upgrade or downgrade** the device so it is not on that firmware version.
9. **Reboot** the device.
10. **Use** the troubleshooting dashboard to confirm the firmware upgraded after the reboot. `[Link removed]`
    - After the reboot, the telemetry service logs and the Firmware Server panels show whether the upgrade was attempted.
    - If the upgrade was attempted and succeeded (it can take about 10 to 30 minutes), the final panel, "DHCP Reported Firmware," shows the new version. That version matches the default firmware field in the device catalog.

### 3.2 Excluding a Device

This test validates the exclusion logic.

1. **Navigate** to the device information page for your environment.
2. **Copy** a MAC address (CM, cable modem) from the environment table and **paste** it into a terminal with `device-search <MAC address>`.
3. **Confirm** the `leaseStart` date is within the last couple of days.

   `[Screenshot: terminal output showing leaseStart]`
4. **Log in** to the network query tool and **click** the hamburger menu icon in the top left.
5. **Click** the "DOCSIS" drop-down and **select** "Query."
6. **Paste** the MAC address (CM) into the Cable Modem field and **click** the "Search" button.
7. **Confirm** the result shows an "Operational" state. This confirms the device is online.

   `[Screenshot: network query tool result]`
8. **Log in** to the management application. (The page is environment specific. The example uses the QA environment.)
9. **Click** the "Firmware Update" drop-down, then **click** "Device Exclusion List."
10. **Paste** the copied CM into the MAC address field in the table. This confirms whether the device is already on the exclusion list.

    `[Screenshot: exclusion list MAC address check]`
11. **Stop here if the device is in the list.** If it is not, continue to step 12.
12. **Select** the "IP Version." You find it in the terminal output under `"type":`.
13. **Type** "Manual" in the "Reason" field.
14. **Paste** the Jira ticket number in the "Detail" field.
15. **Click** the "Add Exclusion" button.
16. **Click** the "Refresh Table" button.
17. **Paste** the same MAC address in the "MAC address" field below the "Refresh Table" button.
18. The MAC address fills in the table. The device is now excluded.

#### 3.2.1 Validate Current Device Behavior and Target Firmware Version

This section determines the device's current firmware version and whether you need to downgrade it, so you can test whether it upgrades as expected.

1. **Log in** to the management application.
2. **Click** the "Device Catalog" drop-down, then **select** "Device Records."
3. **Paste** the device's current model into the "Model" field. You find it in the terminal output under `"model":`.
4. **Click** the "Search" button.
5. **Click** the "Show Firmware" button.
6. **Scroll** down and view the Catalog Results.
7. **Confirm** the device's current firmware version. You find it in the terminal output under `"firmwareVersion":`.
8. **Search** the Catalog Results (Ctrl+F) for that exact firmware version, and **copy** the previous firmware version listed above it.
9. **Click** the "Firmware Update" drop-down, then **click** "Firmware Files."
10. **Paste** the previous firmware version in the "File Name" field.
11. **Write down** this firmware version for the next step.

#### 3.2.2 Downgrading the Device

1. **Copy** the MAC address from the terminal output.
2. **Click** the "Utilities" drop-down, then **select** "Device Finder."
3. **Paste** the MAC address in the "Device MAC or IP Address" field.
4. **Click** the "Submit" button.
5. **Click** "SNMP Lookup Information" and check the Software Revision section.
6. **Click** the "Change Firmware Version" button and **select** the earlier firmware from the drop-down.
7. **Click** the "Update" button.

#### 3.2.3 Resetting the Device

DFS evaluates a device only when it reboots and first comes online. If a device is online and working as expected, DFS does not look at it.

1. **Log in** to Splunk.
2. **Click** the "Search" option in the top left.
3. **Type** your environment and the device's MAC address.
4. **Click** the drop-down to the left of the search icon and **update** the Earliest field to 10 minutes. This retrieves the most recent logs for the device.
5. **Click** the search icon on the right.
6. **Open** a new tab or window and **log in** to the provisioning server for the environment.
7. **Click** the "Devices" option on the left panel.
8. **Paste** the MAC address of the device.
9. After the device fills in, **click** the "Reset" button.

#### 3.2.4 Check the Telemetry Upgrade or Telemetry Firmware

Checking the Splunk logs below confirms DFS excludes the right devices and upgrades the rest.

1. **Navigate** back to the network query tool and **paste** the MAC address in the Cable Modem field.
2. **Click** the "Search" button.
3. The result shows the device as "Offline."
4. **Wait** about 10 seconds and **click** the "Search" button again. The device status returns to online, and you can view the device in DFS.
5. **Navigate** back to Splunk and **type** your environment, host, and MAC address. For example:

   ```text
   index=<env-index> host=*dfs* (00:00:5e:00:53:01 OR 00005e005301)
   ```
6. **Click** the "Search" icon again to refresh the device's logs.

   ```json
   {
     "@timestamp": "2025-01-01T12:00:00.000Z",
     "dd.env": "<environment>",
     "dd.service": "dfs-streams",
     "log_level": "INFO",
     "logger_name": "com.example.dfs.helper.ExclusionRuleTransformer",
     "message": "Device 00:00:5e:00:53:01 exempted based on Region <region> AND GATEWAY_ADDRESS 2001:db8::1, matched rule named <rule-name>",
     "thread_name": "dfs-lease-avro-consumer-StreamThread-1"
   }
   ```
7. **Confirm** the device was excluded because it matched the rule in the message (here, `2001:db8::1`).
8. **Go back** to the management application, **click** the "Firmware Update" drop-down, and **select** "Exclusion Criteria."
9. **Paste** the gateway address in the Gateway Address field. The rule appears in the table.
10. **Go back** to Splunk and **search** `index=<env-index> host=*dfs* snmp`, then expand the search time to 10 hours.
11. **Scroll** through the logs and look for a Telemetry Upgrade or Telemetry Firmware entry.

    ```json
    {
      "@timestamp": "2025-01-01T12:15:00.000Z",
      "dd.service": "dfs-streams",
      "log_level": "DEBUG",
      "logger_name": "com.example.dfs.service.UpgradeStatusService",
      "message": "Status from upgradeResult value {\"macId\": \"00:00:5e:00:53:02\", \"networkProtocol\": \"IPv6\", \"ipAddress\": \"2001:db8::2\", \"deviceType\": \"cm\", \"currentFirmwareVersion\": \"MODEL-01.00.01\", \"requiredFirmwareVersion\": \"MODEL-01.00.02\", \"model\": \"MODEL\", \"vendor\": \"ExampleVendor\", \"numberOfAttempts\": 1, \"status\": \"IN_PROGRESS\", \"statusCode\": \"Upgrade Successfully placed\"}"
    }
    ```
