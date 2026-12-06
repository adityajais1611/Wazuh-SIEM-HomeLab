# File Integrity Monitoring (FIM) Using Wazuh

## 1. Project Overview

This investigation demonstrates how Wazuh File Integrity Monitoring (FIM), implemented through the Syscheck module, detects newly created files and changes to monitored files.

The objective was to configure file monitoring on a Kali Linux endpoint, generate controlled file activity, and investigate the resulting alerts through the Wazuh Dashboard.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| SIEM Server | Ubuntu |
| Monitored Endpoint | Kali Linux |
| Wazuh Agent | Kali-Lab (ID: 001) |
| Monitoring Module | Syscheck (FIM) |
| Monitoring Mode | Real-time |

## 3. FIM Configuration

The Syscheck configuration on the Kali endpoint was updated in:

`/var/ossec/etc/ossec.conf`

The monitored paths included:

| Monitored path | Configuration |
|---|---|
| `/home/kali/fim-lab` | Real-time monitoring |
| `/etc/ssh/sshd_config` | Real-time monitoring, `check_all="yes"` |
| `/etc/passwd` | Real-time monitoring, `check_all="yes"` |
| `/etc/shadow` | Real-time monitoring, `check_all="yes"` |
| `/etc/group` | Real-time monitoring, `check_all="yes"` |
| `/etc/gshadow` | Real-time monitoring, `check_all="yes"` |

The configuration used the following entries:

```xml
<directories realtime="yes">/home/kali/fim-lab</directories>
<directories realtime="yes" check_all="yes">/etc/ssh/sshd_config</directories>
<directories realtime="yes" check_all="yes">/etc/passwd</directories>
<directories realtime="yes" check_all="yes">/etc/shadow</directories>
<directories realtime="yes" check_all="yes">/etc/group</directories>
<directories realtime="yes" check_all="yes">/etc/gshadow</directories>
```

The `check_all="yes"` option enables checks across the available file attributes. Real-time monitoring allows Wazuh to detect supported changes without waiting for the next scheduled scan.

## 4. Experiment Methodology

The experiment was performed in the controlled Kali Linux lab environment.

1. Configured the directories in the Syscheck section of `ossec.conf`.
2. Used the dedicated test directory `/home/kali/fim-lab`.
3. Created a test file named `test.txt`.
4. Modified the contents of the test file.
5. Reviewed the resulting Syscheck events in the Wazuh Dashboard.
6. Also observed an integrity change involving `/etc/gshadow`.

## 5. Detection & Results

### 5.1 New File Detection

Wazuh detected the creation of `/home/kali/fim-lab/test.txt`.

**Alert details:**

- **Rule ID:** 554
- **Rule Description:** File added to the system.
- **Agent:** Kali-Lab (ID: 001)
- **Decoder:** `syscheck_new_entry`
- **Monitoring Mode:** Real-time

This confirmed that Wazuh detected a new file in the monitored directory.

### 5.2 File Modification Detection

After the test file was modified, Wazuh generated an integrity-change alert.

**Alert details:**

- **Rule ID:** 550
- **Rule Description:** Integrity checksum changed.
- **Agent:** Kali-Lab (ID: 001)
- **Decoder:** `syscheck_integrity_changed`
- **Monitoring Mode:** Real-time

The event details for `/home/kali/fim-lab/test.txt` showed changes to file metadata and integrity attributes, including size, modification time, MD5, SHA-1 and SHA-256 checksums.

This demonstrated that Wazuh can identify changes to a monitored file by comparing its recorded attributes with the updated file state.

### 5.3 Monitoring a Sensitive System File

An integrity-change event was also observed for:

`/etc/gshadow`

The event details included before-and-after metadata and checksum values. This demonstrated that the configured monitoring extended beyond the test directory to a sensitive system account file.

Sensitive file contents and password hashes are intentionally not reproduced in this report.

## 6. Investigation & Analysis

The Wazuh Dashboard was used to filter Syscheck events and inspect individual alert documents.

Key observations:

- Rule ID 554 identified the addition of a new file.
- Rule ID 550 identified an integrity checksum change.
- The event details exposed the affected file path and the monitoring mode.
- Before-and-after metadata and checksum fields provided useful context for investigating file changes.
- Monitoring of account-related files such as `/etc/passwd`, `/etc/shadow`, `/etc/group` and `/etc/gshadow` can help identify unexpected changes to system account data.

A FIM alert indicates that a monitored file changed. It does not, by itself, establish whether the change was malicious. An analyst must validate the change against expected administrative activity and system context.

## 7. Learning Outcomes

Through this experiment, I gained practical experience in:

- Configuring Wazuh Syscheck for real-time file monitoring.
- Monitoring Linux system and account-related files.
- Detecting newly created files and file modifications.
- Understanding Wazuh FIM alert rules and event fields.
- Comparing file metadata and integrity checksums.
- Investigating file integrity events through the Wazuh Dashboard.

## 8. Conclusion

This experiment demonstrated how Wazuh FIM can monitor critical Linux files and detect changes in a controlled home lab environment.

By creating and modifying a test file, then examining an integrity-change event involving `/etc/gshadow`, I gained practical exposure to file integrity monitoring and the investigation of endpoint changes.

This investigation is part of my ongoing work to develop practical Blue Team and SOC Analyst skills.

---

**Environment:** Personal Cybersecurity Home Lab  
**Platform:** Wazuh SIEM  
**Endpoint:** Kali Linux  
**Project Status:** Completed

> **Security note:** Screenshots published in this repository should be reviewed and redacted to avoid exposing private IP addresses, usernames, hostnames, file contents, or password hashes.

## 9. Evidence

All evidence screenshots are stored in `screenshots/FIM%20Screenshots/`.

### 9.1 Syscheck Configuration

![Wazuh FIM Configuration](../screenshots/FIM%20Screenshots/fim-ossec-config.png)

### 9.2 FIM Event Overview

![FIM Events Overview](../screenshots/FIM%20Screenshots/fim-events-overview.png)

### 9.3 New File Detection

**New file event:**

![New File Event](../screenshots/FIM%20Screenshots/fim-new-file-event.png)

**New file alert details:**

![New File Alert Details](../screenshots/FIM%20Screenshots/fim-new-file-alert-details.png)

### 9.4 File Modification Detection

![File Modification Alert Details](../screenshots/FIM%20Screenshots/fim-file-modification-alert-details.png)

### 9.5 Sensitive System File Integrity Change

![Gshadow Integrity Details](../screenshots/FIM%20Screenshots/fim-gshadow-integrity-details.png)

