# Linux User & Account Activity Monitoring Using Wazuh

## 1. Project Overview

This investigation explores how Wazuh collects and presents Linux account-management activity from a monitored Kali Linux endpoint.

The experiment focused on creating and deleting a test user and creating a test group, then reviewing the resulting events in the Wazuh Dashboard. The goal was to understand how account-related system activity appears in SIEM logs and how an analyst can inspect the associated event fields.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| SIEM Server | Wazuh OVA |
| Monitored Endpoint | Kali Linux |
| Wazuh Agent | Kali-Lab (ID: 001) |
| Log source | Linux system journal |
| Monitoring interface | Wazuh Dashboard |

## 3. Experiment Methodology

The activity was generated manually on the Kali Linux endpoint in the controlled home lab.

1. Created a test group and reviewed the resulting event.
2. Created a test user and reviewed the account-creation event.
3. Deleted the test user and reviewed the deletion-related event.
4. Inspected the corresponding event documents in the Wazuh Dashboard, including the agent, decoder, full log, rule description and rule ID fields.

The test account and group were created only for this experiment.

## 4. Detection & Results

### 4.1 Group Creation

Wazuh detected the creation of a new Linux group.

**Observed alert details:**

- **Rule ID:** 5901
- **Rule Description:** New group added to the system.
- **Rule Level:** 8
- **Agent:** Kali-Lab (ID: 001)
- **Decoder:** `groupadd`
- **Log source:** `journald`

The event document included the group name and GID, allowing the activity to be tied to the account-management operation.

**Evidence: Group creation overview**

![Group Creation Overview](../screenshots/UAM%20Screenshots/group-creation-overview.png)

**Evidence: Group creation event details**

![Group Creation Details](../screenshots/UAM%20Screenshots/group-creation-details.png)

### 4.2 User Creation

Wazuh detected the creation of a new Linux user.

**Observed alert details:**

- **Rule ID:** 5902
- **Rule Description:** New user added to the system.
- **Rule Level:** 8
- **Agent:** Kali-Lab (ID: 001)
- **Decoder:** `useradd`
- **Log source:** `journald`

The event details exposed account attributes such as the username, UID, GID, home directory and login shell.

**Evidence: User creation event details**

![User Creation Details](../screenshots/UAM%20Screenshots/user-creation-details.png)

### 4.3 User Deletion

A user-deletion operation was also recorded by the endpoint and appeared in the Wazuh Dashboard.

**Observed alert details:**

- **Rule ID:** 5903
- **Rule Description:** Group (or user) deleted from the system.
- **Rule Level:** 3
- **Agent:** Kali-Lab (ID: 001)
- **Decoder:** `open-userdel`
- **Log source:** `journald`

The event's `full_log` field recorded the user-deletion command. The rule description is generic, so the event details and underlying log message are important when distinguishing a user deletion from a group deletion.

**Evidence: User deletion event details**

![User Deletion Details](../screenshots/UAM%20Screenshots/user-deletion-details.png)

**Evidence: Deletion events overview**

![Deletion Events Overview](../screenshots/UAM%20Screenshots/deletion-events-overview.png)

### 4.4 Account Activity Context

The dashboard also recorded a successful sudo-to-root event during the account-management activity.

**Observed alert details:**

- **Rule ID:** 5402
- **Rule Description:** Successful sudo to ROOT executed.
- **Rule Level:** 3
- **Agent:** Kali-Lab (ID: 001)

This event provides additional context around privileged administrative activity. A successful sudo event alone does not indicate malicious behaviour.

**Evidence: Account activity overview**

![Account Activity Overview](../screenshots/UAM%20Screenshots/account-activity-overview.png)

## 5. Investigation & Analysis

The Wazuh Dashboard was used to filter events by rule ID and inspect individual event documents.

Key observations:

- Group creation generated Rule ID 5901.
- User creation generated Rule ID 5902.
- The observed user-deletion event generated Rule ID 5903.
- The event documents exposed useful context through fields such as `agent.name`, `decoder.name`, `full_log`, `data` and `rule.description`.
- The Linux journal provided the underlying account-management log messages.
- The generic description for Rule ID 5903 makes inspection of the decoder and full log especially important.

These events demonstrate how account-management activity can be monitored and investigated centrally through a SIEM.

## 6. Important Notes

- Rule IDs and descriptions shown here are the values observed in this lab's Wazuh ruleset. Custom rules, rule updates and different log sources can affect detection behaviour.
- A low-severity alert is still useful context for an investigation; severity alone does not determine whether an event is suspicious.
- Account creation, deletion and privileged commands can be legitimate administrative actions. Their significance depends on the user, host, timing, authorisation and surrounding activity.
- Group deletion was not included as a confirmed detection result in this report.

## 7. Learning Outcomes

Through this experiment, I gained practical experience in:

- Monitoring Linux user and group management activity.
- Identifying account-creation and deletion events in Wazuh.
- Inspecting Wazuh rule IDs, alert levels and decoders.
- Analysing Linux journal messages through SIEM event documents.
- Using event context to distinguish similar account-management operations.
- Reviewing privileged sudo activity alongside account changes.

## 8. Conclusion

This experiment provided hands-on exposure to Linux account activity monitoring with Wazuh. By generating controlled user and group management events and investigating the resulting records, I learned how endpoint logs are collected, parsed and presented for security monitoring.

This investigation is part of my ongoing work to develop practical Blue Team and SOC Analyst skills.

---

**Environment:** Personal Cybersecurity Home Lab  
**Platform:** Wazuh SIEM  
**Endpoint:** Kali Linux  
**Project Status:** Completed
