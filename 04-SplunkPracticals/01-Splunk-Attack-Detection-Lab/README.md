# Splunk Security Monitoring and Attack Detection Lab

## 1. Objective

The objective of this practical lab is to use Splunk Enterprise to monitor and investigate suspicious activities against an Ubuntu web server.

Three attack scenarios are simulated in an isolated VirtualBox lab:

1. Directory brute-force attack using DIRB.
2. Cross-Site Scripting (XSS) testing using an encoded script payload.
3. SSH password-guessing simulation using Hydra.

Splunk is used to collect and analyse Apache access logs and SSH authentication logs, identify suspicious source IP addresses, and create monitoring dashboards.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualisation | Oracle VirtualBox |
| Attacker Machine | Kali Linux |
| Target Machine | Ubuntu Linux |
| Web Server | Apache2 |
| SIEM | Splunk Enterprise |
| Apache Access Log | `/var/log/apache2/access.log` |
| SSH Authentication Log | `/var/log/auth.log` |

### 2.1 IP Address Configuration

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | `KaliIP` | Attacker / Source |
| Ubuntu Linux | `UbuntuIP` | Target / Web Server |

**Note:** `KaliIP` and `UbuntuIP` are placeholders. Replace them with the actual IP addresses assigned to your virtual machines.

## 3. Lab Architecture and Log Collection

The lab consists of three main components:

- **Kali Linux:** Generates simulated attack traffic.
- **Ubuntu Linux:** Hosts the Apache2 web server and SSH service.
- **Splunk Enterprise:** Collects and analyses security logs.

### Log Sources

| Log File | Purpose |
|---|---|
| `/var/log/apache2/access.log` | HTTP requests, DIRB activity and XSS test requests |
| `/var/log/auth.log` | SSH authentication failures |

The logs generated on Ubuntu are collected and indexed in Splunk for investigation.

---

## 4. Attack Scenario 1 – Directory Brute-Force Attack (DIRB)

### 4.1 Objective

Identify automated directory and file discovery attempts against the Apache web server.

### 4.2 Attack Execution – Kali Linux

Execute the following command on Kali Linux:

```bash
dirb http://UbuntuIP
```

DIRB sends multiple HTTP requests to discover directories and files on the target web server.

Requests for unavailable resources generate HTTP 404 responses.

### 4.3 Splunk Investigation

**Log Source:** `/var/log/apache2/access.log`

**SPL Query – Directory Brute-Force Attackers IPs**

```spl
index=* source="/var/log/apache2/access.log" "404" AND "GET"
| table clientip
| stats count by clientip
```

### 4.4 Investigation

The query identifies client IP addresses generating HTTP GET requests associated with 404 responses.

The count helps identify IP addresses generating repeated requests.

Expected attacker source IP: `KaliIP`.

---

## 5. Attack Scenario 2 – Cross-Site Scripting (XSS)

### 5.1 Objective

Identify suspicious HTTP requests containing an encoded JavaScript payload.

### 5.2 Attack Execution – Ubuntu Web Server

Access the Ubuntu Apache web server using a browser.

Execute the following URL-encoded XSS test request:

```text
http://UbuntuIP/%3Cscript%3Ealert(%221%22);%3C/script%3E
```

The encoded characters represent HTML script tags.

Each time the URL is refreshed, another HTTP request is generated and recorded in the Apache access log.

### 5.3 Splunk Investigation

**Log Source:** `/var/log/apache2/access.log`

**SPL Query – XSS Attackers IP**

```spl
index=* source="/var/log/apache2/access.log" "script" AND "%3C" AND "%3E"
| table clientip
| stats count by clientip
```

### 5.4 Investigation

The query searches Apache access logs for requests containing script-related text and URL-encoded angle brackets.

The results identify client IP addresses associated with these suspicious requests.

Expected attacker source IP: `KaliIP`, if the request originates from Kali.

This is a basic pattern-based detection and does not independently confirm successful XSS exploitation.

---

## 6. Attack Scenario 3 – SSH Password Cracking Using Hydra

### 6.1 Objective

Monitor repeated failed SSH authentication attempts and identify suspicious source IP addresses.

### 6.2 Step 1 – Start SSH Service on Ubuntu

Execute on Ubuntu Linux:

```bash
sudo service ssh start
```

### 6.3 Step 2 – Execute Password Testing on Kali

Execute on Kali Linux:

```bash
sudo hydra -L usernames.txt -P passwords.txt ssh://UbuntuIP
```

Command explanation:

- `-L usernames.txt`: Specifies the username list.
- `-P passwords.txt`: Specifies the password list.
- `ssh://UbuntuIP`: Specifies the target SSH service.

This generates SSH authentication attempts against the Ubuntu lab machine.

### 6.4 Step 3 – Splunk Investigation

**Log Source:** `/var/log/auth.log`

**SPL Query – Failed SSH Authentication Attempts**

```spl
index=* source="/var/log/auth.log" "Failed password"
```

### 6.5 Investigation

The query identifies failed SSH authentication events.

The events contain information such as:

- Attempted username.
- Source IP address.
- SSH process information.
- Timestamp of authentication failure.

These events help identify repeated authentication attempts and potential password-guessing activity.

Expected attacker source IP: `KaliIP`.

---

## 7. Splunk Dashboard 1 – Web Attack Monitoring

**Dashboard Name:** Akshatha Dashboard

This dashboard focuses on Apache web server monitoring and suspicious HTTP requests.

### 7.1 Panel 1 – XSS Attackers IP

- Visualisation: Pie Chart.
- Purpose: Display source IP addresses associated with suspicious XSS requests.
- Data Source: Apache access logs.

**SPL Query:**

```spl
index=* source="/var/log/apache2/access.log" "script" AND "%3C" AND "%3E"
| table clientip
| stats count by clientip
```

### 7.2 Panel 2 – Real-Time Apache Logs

- Visualisation: Events Table.
- Purpose: Monitor incoming Apache HTTP requests in real time.
- Data Source: Apache access logs.

**SPL Query:**

```spl
index=* source="/var/log/apache2/access.log"
```

This panel displays incoming HTTP requests generated during DIRB and XSS testing.

### Dashboard 1 Screenshot

![Web Attack Monitoring Dashboard](screenshots/03-splunk-dashboard-1.png)

---

## 8. Splunk Dashboard 2 – Brute-Force Attack Monitoring

**Dashboard Name:** Akshatha_Second Dashboard

This dashboard focuses on directory discovery activity and SSH authentication failures.

### 8.1 Panel 1 – Directory Brute-Force Attackers IPs List

- Visualisation: Table.
- Purpose: Identify source IP addresses generating repeated HTTP GET requests with 404 responses.
- Data Source: Apache access logs.

**SPL Query:**

```spl
index=* source="/var/log/apache2/access.log" "404" AND "GET"
| table clientip
| stats count by clientip
```

### 8.2 Panel 2 – Password Cracking – SSH

- Visualisation: Events Table.
- Purpose: Display failed SSH authentication attempts.
- Data Source: SSH authentication logs.

**SPL Query:**

```spl
index=* source="/var/log/auth.log" "Failed password"
```

### Dashboard 2 Screenshot

![Brute-Force Monitoring Dashboard](screenshots/05-splunk-dashboard-2.png)

---

## 9. Attack Execution Screenshots

### 9.1 DIRB Attack – Kali Linux

![DIRB Attack Execution](screenshots/01-kali-dirb-scan.png)

### 9.2 XSS Test – Browser

![XSS Test in Browser](screenshots/02-xss-test-browser.png)

### 9.3 Hydra SSH Password Testing – Kali Linux

![Hydra SSH Attack Execution](screenshots/04-kali-hydra-test.png)

---

## 10. Key Learnings

Through this practical lab, I gained hands-on experience in:

- Monitoring Apache access logs using Splunk.
- Identifying suspicious HTTP GET requests.
- Understanding HTTP 404 responses during directory discovery.
- Detecting suspicious URL-encoded XSS request patterns.
- Monitoring failed SSH authentication attempts.
- Identifying source IP addresses associated with suspicious activities.
- Writing SPL queries using search, table and stats commands.
- Creating separate dashboards for different security monitoring use cases.
- Understanding how SIEM tools support security monitoring and investigation.

## 11. Conclusion

This lab demonstrates how Splunk Enterprise can be used to monitor web server activity and authentication events.

By simulating DIRB, XSS and SSH password-guessing activity in an isolated lab environment, I was able to generate security-related events, analyse the corresponding logs, identify suspicious source IP addresses and build two monitoring dashboards.

The practical exercise provided hands-on experience with log analysis, SPL searches, dashboard creation and basic SOC investigation workflows.
