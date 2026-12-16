# Splunk Threat Intelligence Integration – VirusTotal & AbuseIPDB

## 1. Objective

The objective of this practical lab is to integrate Splunk Enterprise with external threat intelligence platforms using custom workflow actions.

Two threat intelligence platforms are integrated:

1. VirusTotal
2. AbuseIPDB

The integration allows a SOC analyst to select an IP address (`clientip`) from a Splunk event and directly open its reputation lookup page on either platform.

This reduces manual investigation steps and makes threat intelligence lookup more convenient during security event analysis.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM | Splunk Enterprise 10.6.1 |
| Operating System | Ubuntu Linux |
| Attacker / Testing Machine | Kali Linux |
| Threat Intelligence Platform 1 | VirusTotal |
| Threat Intelligence Platform 2 | AbuseIPDB |
| Workflow Action Type | Link |
| Event Field | `clientip` |
| Browser | Firefox |

## 3. Integration Architecture

The integration uses Splunk custom workflow actions to connect security events with external threat intelligence platforms.

### Workflow Overview

1. Splunk receives and indexes log events.
2. An event contains a `clientip` field.
3. Custom workflow actions are configured in Splunk.
4. The analyst selects an event and opens the Event Actions menu.
5. VirusTotal and AbuseIPDB lookup options are displayed.
6. The analyst selects the required threat intelligence platform.
7. The browser opens the corresponding IP reputation page.

### Workflow Diagram

```text
             Splunk Enterprise
                    |
                    v
             Select an Event
                    |
                    v
              Event Actions
                    |
             +------+------+
             |             |
             v             v
         VirusTotal     AbuseIPDB
             |             |
             v             v
        IP Reputation  IP Reputation
          Results        Results
```

## 4. VirusTotal Integration

### 4.1 Objective

Configure a custom Splunk workflow action to perform an IP reputation lookup using VirusTotal.

### 4.2 Configure VirusTotal Workflow Action

Navigate to:

**Splunk → Settings → Fields → Workflow Actions → Add New**

Configure the following settings:

| Setting | Configuration |
|---|---|
| Destination App | `search` |
| Name | `Virustotal` |
| Label | `Virustotal$clientip$` |
| Apply only to the following fields | `clientip` |
| Apply only to the following event types | Leave blank |
| Show action in | Both |
| Action type | `link` |
| URI | `https://www.virustotal.com/gui/ip-address/$clientip$` |
| Open link in | New window |
| Link method | GET |

### 4.3 Configuration Explanation

- **Name:** Identifies the custom workflow action within Splunk.
- **Label:** Displays the VirusTotal action with the selected IP address.
- **Field:** Restricts the action to events containing `clientip`.
- **Action type:** Link creates a clickable external URL.
- **URI:** Uses the dynamic `$clientip$` token to pass the selected IP address.
- **Open link in:** Opens the lookup in a new browser window.

### 4.4 VirusTotal URL

```text
https://www.virustotal.com/gui/ip-address/$clientip$
```

The `$clientip$` token is dynamically replaced with the IP address from the selected Splunk event.

### VirusTotal Workflow Configuration

![VirusTotal Workflow Configuration](screenshots/Virustotal_Workflow_actions_automated.webp)

## 5. AbuseIPDB Integration

### 5.1 Objective

Configure a second custom workflow action in Splunk to perform IP reputation lookups using AbuseIPDB.

### 5.2 Configure AbuseIPDB Workflow Action

Navigate to:

**Splunk → Settings → Fields → Workflow Actions → Add New**

Configure the following settings:

| Setting | Configuration |
|---|---|
| Destination App | `search` |
| Name | `abuseipdb` |
| Label | `abuseipdb $clientip$` |
| Apply only to the following fields | `clientip` |
| Apply only to the following event types | Leave blank |
| Show action in | Both |
| Action type | `link` |
| URI | `https://www.abuseipdb.com/check/$clientip$` |
| Open link in | New window |
| Link method | GET |

### 5.3 Configuration Explanation

- **Name:** Identifies the AbuseIPDB workflow action.
- **Label:** Displays the AbuseIPDB action with the selected IP address.
- **Field:** Restricts the action to events containing `clientip`.
- **Action type:** Link creates a clickable external URL.
- **URI:** Dynamically passes the selected IP address to AbuseIPDB.
- **Open link in:** Opens the lookup in a new browser window.

### 5.4 AbuseIPDB URL

```text
https://www.abuseipdb.com/check/$clientip$
```

The `$clientip$` token is dynamically replaced with the IP address from the selected Splunk event.

### AbuseIPDB Workflow Configuration

![AbuseIPDB Workflow Configuration](screenshots/abuseipdb_Workflow_actions_automated.webp)

## 6. Testing the Workflow Actions in Splunk

### 6.1 Search for an Event

Execute a Splunk search that returns events containing the `clientip` field.

Example:

```spl
index=* 
```

Select an event from the search results.

### 6.2 Open Event Actions

1. Expand the selected event.
2. Click the Event Actions menu.
3. Verify that both VirusTotal and AbuseIPDB options are available.
4. Select the desired platform.

Splunk dynamically passes the selected event's `clientip` value to the corresponding URL.

### Both Threat Intelligence Actions in Splunk

![VirusTotal and AbuseIPDB Event Actions](screenshots/both_eventactions.webp)

## 7. AbuseIPDB Investigation Results

After selecting the AbuseIPDB workflow action, the browser opens the corresponding IP reputation page.

### Observed Results

The displayed AbuseIPDB results included:

| Attribute | Observed Result |
|---|---|
| Abuse Confidence Score | 0% |
| Risk Classification | Low Risk |
| Database Status | Not found in database |
| Usage Type | Data Center / Web Hosting / Transit |
| Abuse Reports | No reports found |

### Investigation Notes

The displayed IP address had an Abuse Confidence Score of 0%.

AbuseIPDB indicated that the IP address had not been reported in its database.

The results also showed its hosting-related usage type.

A 0% abuse confidence score does not guarantee that an IP address is harmless. It only reflects the information available in AbuseIPDB at the time of the lookup.

### AbuseIPDB IP Reputation Results

![AbuseIPDB IP Reputation Results](screenshots/abuseipdb_website.webp)

## 8. VirusTotal and AbuseIPDB – Comparison

| Feature | VirusTotal | AbuseIPDB |
|---|---|---|
| Purpose | IP reputation and threat intelligence | IP abuse reputation |
| Splunk Integration | Custom workflow action | Custom workflow action |
| Event Field | `clientip` | `clientip` |
| Action Type | Link | Link |
| Lookup Method | Browser-based | Browser-based |
| Result | Security vendor detections and reputation | Abuse confidence score and reported activity |

Both platforms provide complementary information that can support an analyst during IP investigation.

Their results should be treated as intelligence sources rather than definitive proof that an IP address is malicious or safe.

## 9. Key Learnings

Through this practical lab, I gained hands-on experience in:

- Creating custom workflow actions in Splunk Enterprise.
- Integrating Splunk with external threat intelligence platforms.
- Configuring VirusTotal IP reputation lookups.
- Configuring AbuseIPDB IP reputation lookups.
- Using dynamic field values in workflow action URLs.
- Restricting workflow actions to specific event fields.
- Accessing external threat intelligence directly from Splunk events.
- Comparing IP reputation information from multiple sources.
- Improving the efficiency of SOC investigation workflows.

## 10. Conclusion

This practical demonstrates how Splunk Enterprise can be extended using custom workflow actions to integrate external threat intelligence platforms.

By integrating VirusTotal and AbuseIPDB, I configured two separate IP reputation lookup options within the Splunk Event Actions menu.

The integration allows an analyst to investigate suspicious source IP addresses directly from Splunk without manually copying and pasting IP addresses into external platforms.

This practical demonstrates hands-on experience with SIEM customisation, threat intelligence integration and SOC investigation workflows.
