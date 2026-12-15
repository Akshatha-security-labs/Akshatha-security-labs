# Automated HTTP Request Generation and Apache Log Monitoring with Splunk

## 1. Objective

Generate automated HTTP requests from Kali Linux, capture the requests in Apache access logs on Ubuntu, and monitor and investigate the events using Splunk Enterprise.

This practical exercise demonstrates HTTP request automation, web server log monitoring, basic SPL searches, and Splunk dashboard creation.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Testing VM | Kali Linux |
| Kali IP | 192.168.56.10 |
| Web Server / SIEM VM | Ubuntu |
| Ubuntu IP | 192.168.56.30 |
| Web Server | Apache 2.4.58 |
| SIEM | Splunk Enterprise 10.6.1 |
| Log File | /var/log/apache2/access.log |
| Splunk Index | mylogs |

## 3. Lab Architecture

```text
Kali Linux
192.168.56.10
     |
     | HTTP Requests (curl)
     |
     v
Ubuntu Apache Web Server
192.168.56.30
     |
     v
Apache Access Log
/var/log/apache2/access.log
     |
     v
Splunk Enterprise
     |
     v
Splunk Dashboard
```

## 4. Creating the Bash Script in Kali Linux

### Step 1: Create the script

```bash
nano xss-test.sh
```

### Step 2: Add the following code

```bash
#!/bin/bash

TARGET='http://192.168.56.30/%3Cscript%3Ealert%28%221%22%29%3B%3C%2Fscript%3E'

for i in {1..10}
do
    echo "Sending request $i of 10"

    curl -s -o /dev/null \
    -A "Kali-Bash-XSS-Lab" "$TARGET"

    sleep 1
done

echo "All 10 requests completed."
```

### Step 3: Make the script executable

```bash
chmod +x xss-test.sh
```

### Step 4: Execute the script

```bash
./xss-test.sh
```

The script sends 10 HTTP GET requests to the Ubuntu Apache server.

A custom User-Agent (`Kali-Bash-XSS-Lab`) is used to distinguish automated requests from normal browser traffic.

## 5. Verifying Apache Access Logs

On Ubuntu, monitor incoming requests using:

```bash
sudo tail -f /var/log/apache2/access.log
```

Example log entry:

```text
192.168.56.10 - - [15/Dec/2026:12:35:38 +0100]
"GET /%3Cscript%3Ealert%28%221%22%29%3B%3C%2Fscript%3E HTTP/1.1"
404 436 "-" "Kali-Bash-XSS-Lab"
```

### Understanding the log entry

| Field | Description |
|---|---|
| 192.168.56.10 | Source IP (Kali) |
| GET | HTTP request method |
| URL path | Encoded XSS test payload |
| HTTP/1.1 | HTTP protocol |
| 404 | HTTP response status |
| 436 | Response size |
| Kali-Bash-XSS-Lab | Custom User-Agent |

**Observation:** Apache successfully received and recorded the requests. The HTTP 404 response indicates that the requested URL path was not found.

## 6. Configuring Apache Log Monitoring in Splunk

The Apache access log was configured as a monitored input in Splunk.

The following search was used to retrieve Apache events:

```spl
index=* source="/var/log/apache2/access.log"
```

The events appeared in Splunk with the following fields:

- Host: ubuntu
- Source: /var/log/apache2/access.log
- Sourcetype: access-too_small
- Index: mylogs

## 7. Investigating Automated Requests

### Search 1: Identify Bash-generated requests

```spl
index=mylogs "Kali-Bash-XSS-Lab"
```

This search identifies events containing the custom User-Agent.

### Search 2: Identify unsuccessful HTTP requests

```spl
index=mylogs "Kali-Bash-XSS-Lab" "404"
```

This search identifies automated requests that received HTTP 404 responses.

### Search 3: Identify browser-generated requests

```spl
index=mylogs Firefox
```

This helps distinguish browser traffic from automated test requests.

## 8. Creating a Splunk Dashboard

A dashboard named **Akshatha's Dashboard** was created in Splunk Enterprise.

The dashboard contains two panels.

### Panel 1: Real-time Apache Logs

**Purpose:** Monitor incoming Apache HTTP requests.

SPL query:

```spl
index=* source="/var/log/apache2/access.log"
```

This panel displays Apache access events, including:

- Event timestamp
- Source IP address
- HTTP request
- HTTP response status
- User-Agent

### Panel 2: XSS Attacker IPs (Bash)

**Purpose:** Identify the source IP addresses associated with automated XSS test requests.

SPL query:

```spl
index=* source="/var/log/apache2/access.log" "Kali-Bash-XSS-Lab"
| table ClientIP
| stats count by ClientIP
```

Explanation:

- `index=*` searches across all indexes.
- `source=` selects the Apache access log.
- `"Kali-Bash-XSS-Lab"` filters for automated test requests.
- `table ClientIP` displays the client IP field.
- `stats count by ClientIP` counts the events for each client IP.

**Observed result:** The dashboard identified `192.168.56.10` as the source IP of the automated requests.

## 9. Key Learnings

1. Created and executed a Bash automation script.
2. Generated HTTP GET requests using curl.
3. Used a custom User-Agent to identify automated traffic.
4. Monitored Apache access logs on Ubuntu.
5. Verified Apache log ingestion in Splunk.
6. Used basic SPL search commands.
7. Identified source IP addresses using `ClientIP`.
8. Counted events by source IP using `stats`.
9. Created a Splunk dashboard with multiple panels.
10. Investigated HTTP 404 responses.

## 10. Conclusion

Successfully generated automated HTTP requests from Kali Linux and monitored the resulting Apache access logs using Splunk Enterprise.

Created a Splunk dashboard to monitor Apache activity and identify source IP addresses associated with automated test requests.

This practical exercise demonstrates the workflow from HTTP request generation to log collection, investigation, and dashboard visualization.

**Security note:** The XSS payload was used as a test string. Its appearance in Apache logs does not establish that an XSS vulnerability exists or that JavaScript was executed.
