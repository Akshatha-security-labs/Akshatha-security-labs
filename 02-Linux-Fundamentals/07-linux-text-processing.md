# Linux Text Processing and Log Analysis

## 1. Overview

Text-processing commands help Linux users organise, filter, count and analyse text data.

These commands are useful for SOC analysts when investigating authentication logs, identifying repeated events and analysing source IP addresses.

## 2. Practical Environment and Input File

The practical exercises were performed in Kali Linux using the `~/linux-practice` directory.

A practice file named `ips.txt` was created to simulate repeated IP address entries.

**File contents:**

```text
192.168.56.30
192.168.56.30
192.168.56.40
192.168.56.30
192.168.56.40
192.168.56.50
```

This file was used to practise sorting, identifying duplicate entries, counting occurrences and ranking IP addresses by frequency.

## 3. Sorting Text with `sort`

The `sort` command arranges lines of text in a specified order.

### 3.1 Alphabetical sorting

```bash
sort ips.txt
```

**Observed output:**

```text
192.168.56.30
192.168.56.30
192.168.56.30
192.168.56.40
192.168.56.40
192.168.56.50
```

### 3.2 Reverse sorting

```bash
sort -r ips.txt
```

This reverses the sorting order.

**Observed output:**

```text
192.168.56.50
192.168.56.40
192.168.56.40
192.168.56.30
192.168.56.30
192.168.56.30
```

### 3.3 Numerical sorting

The `-n` option sorts numerical values in ascending order.

```bash
sort ips.txt | uniq -c | sort -n
```

**Observed output:**

```text
1 192.168.56.50
2 192.168.56.40
3 192.168.56.30
```

### 3.4 Reverse numerical sorting

The `-rn` options combine numerical sorting and reverse order.

```bash
sort ips.txt | uniq -c | sort -rn
```

**Observed output:**

```text
3 192.168.56.30
2 192.168.56.40
1 192.168.56.50
```

### Understanding the options

| Option | Purpose |
|---|---|
| `-r` | Reverses the sorting order |
| `-n` | Sorts numerically |
| `-rn` | Sorts numerically in descending order |

**Important observation:** The numerical sorting examples use the output of `uniq -c`, where the first column contains occurrence counts. This allows the results to be ranked by frequency.

## 4. Counting with `wc`

The `wc` command counts lines, words and bytes.

| Command | Purpose |
|---|---|
| `wc -l` | Counts lines |
| `wc -w` | Counts words |
| `wc -c` | Counts bytes |

### SOC examples

**Count failed password authentication entries:**

```bash
sudo grep "Failed password" /var/log/auth.log | wc -l
```

**Count successful password authentication entries:**

```bash
sudo grep "Accepted password" /var/log/auth.log | wc -l
```

These commands filter matching log entries and count the resulting lines.

**Note:** These commands count matching log lines, not necessarily unique users or login sessions.

## 5. Identifying Duplicate Entries with `uniq`

The `uniq` command identifies or removes consecutive duplicate lines.

### 5.1 Display unique consecutive entries

```bash
uniq ips.txt
```

### 5.2 Count consecutive duplicate entries

```bash
uniq -c ips.txt
```

### Important observation

`uniq` only processes consecutive duplicate lines.

Therefore, sorting the input first is important when identifying all repeated entries.

**Identify unique IP addresses:**

```bash
sort ips.txt | uniq
```

**Count IP address occurrences:**

```bash
sort ips.txt | uniq -c
```

## 6. SOC Practical: IP Frequency Analysis

The objective of this exercise was to identify repeated IP addresses, count their occurrences and rank them by frequency.

### Step 1: Group and count IP addresses

```bash
sort ips.txt | uniq -c
```

**Observed output:**

```text
3 192.168.56.30
2 192.168.56.40
1 192.168.56.50
```

### Step 2: Sort by frequency

**Lowest frequency first:**

```bash
sort ips.txt | uniq -c | sort -n
```

**Highest frequency first:**

```bash
sort ips.txt | uniq -c | sort -rn
```

### Understanding the command sequence

1. `sort ips.txt` groups identical IP addresses together.
2. `uniq -c` counts consecutive duplicate entries.
3. `sort -rn` ranks the results by frequency, highest first.

### Practical observation

| Source IP | Occurrences |
|---|---:|
| 192.168.56.30 | 3 |
| 192.168.56.40 | 2 |
| 192.168.56.50 | 1 |

The source IP `192.168.56.30` appeared most frequently in the practice dataset.

## 7. Combining Commands with Pipes

The pipe symbol (`|`) passes the output of one command to another command.

### Example 1: Count failed authentication events

```bash
sudo grep "Failed password" /var/log/auth.log | wc -l
```

This filters failed-password entries and counts the matching lines.

### Example 2: Identify frequently appearing IP addresses

```bash
sort ips.txt | uniq -c | sort -rn
```

This groups duplicate IP addresses, counts their occurrences and ranks them from highest to lowest frequency.

Combining commands helps create efficient investigation workflows.

## 8. SOC Analyst Relevance

These commands are useful during initial log investigations.

Examples:

- Count failed authentication events using `grep` and `wc -l`.
- Count successful password authentication entries.
- Identify frequently appearing source IP addresses using `sort` and `uniq -c`.
- Rank source IP addresses by frequency using `sort -rn`.
- Organise extracted log entries for easier analysis.
- Combine commands using pipes to reduce manual analysis.

**Important:** A frequently appearing IP address is not automatically malicious. Further investigation and contextual validation are required.

## 9. Commands Practised

- `sort`
- `sort -r`
- `sort -n`
- `sort -rn`
- `uniq`
- `uniq -c`
- `wc -l`
- `wc -w`
- `wc -c`
- `grep`
- Pipes (`|`)

## 10. Screenshot Evidence

### IP Frequency Analysis

![IP Frequency Analysis](https://raw.githubusercontent.com/Akshatha-security-labs/Akshatha-security-labs/main/02-Linux-Fundamentals/screenshots/07-text-processing/01-sort-uniq-ip-frequency-analysis.png)

## 11. Learning Progress

- [x] Alphabetical and reverse sorting
- [x] Numerical sorting
- [x] Counting lines, words and bytes
- [x] Identifying duplicate entries
- [x] Counting IP address occurrences
- [x] Ranking IP addresses by frequency
- [x] Combining commands using pipes
- [x] Applying text-processing commands to SOC-style investigations
