# SSH Authentication Monitoring & Investigation Using Wazuh

## 1. Project Overview

This investigation explores how Wazuh monitors SSH authentication activity, detects repeated authentication failures, and records successful login events in a controlled home lab environment.

The objective was to generate authentication events, observe Wazuh alerts, and investigate the collected security logs.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| Server | Ubuntu |
| Monitored Endpoint | Kali Linux |
| Protocol | SSH |
| Monitoring Tool | Wazuh Dashboard |

## 3. Experiment Methodology

The experiment involved generating multiple failed SSH authentication attempts in a controlled lab environment to simulate brute-force activity.

The resulting events were collected and analysed through the Wazuh Dashboard.

A successful SSH authentication event was also recorded during the experiment.

## 4. Detection: Failed SSH Authentication

Wazuh successfully detected repeated SSH authentication failures and generated security alerts.

**Alert Details:**

- **Rule ID:** 2502
- **Rule Description:** User missed the password more than one time
- **Rule Level:** 10
- **Agent:** Kali-Lab
- **Event Type:** SSH authentication failure

Two matching events were observed in the Wazuh Dashboard.

### Evidence: Authentication Failure Events

![SSH Rule 2502 Events](../screenshots/SSH%20Screenshots/ssh-rule-2502-events.png)

### Evidence: Alert Details

![SSH Rule 2502 Alert Details](../screenshots/SSH%20Screenshots/ssh-rule-2502-alert-details.png)

## 5. Detection: Successful SSH Authentication

During the same lab experiment, Wazuh also recorded a successful SSH authentication event.

**Alert Details:**

- **Rule ID:** 5715
- **Rule Description:** sshd: authentication success
- **Rule Level:** 3
- **Agent:** Kali-Lab
- **Event Type:** SSH authentication success

The event details showed a successful login from the same source IP observed in the authentication failure events.

This provided additional context for investigating authentication activity.

**Note:** The successful authentication event does not establish that the preceding failed attempts resulted in a successful brute-force attack.

### Evidence: Successful Authentication Event

![SSH Rule 5715 Events](../screenshots/SSH%20Screenshots/ssh-rule-5715-events.png)

### Evidence: Successful Authentication Details

![SSH Rule 5715 Alert Details](../screenshots/SSH%20Screenshots/ssh-rule-5715-alert-details.png)

## 6. Investigation & Analysis

The experiment demonstrated how Wazuh can help a SOC analyst monitor and investigate authentication-related activity.

Key observations:

- Repeated SSH authentication failures generated Rule ID 2502 alerts.
- The detected failure events had a rule level of 10.
- A successful SSH authentication generated Rule ID 5715.
- The successful login event provided additional context for reviewing authentication activity.
- The Wazuh Dashboard allowed inspection of individual event details and associated log fields.

## 7. Learning Outcomes

Through this experiment, I gained practical experience in:

- Monitoring SSH authentication activity.
- Understanding Wazuh detection rules and alert levels.
- Investigating failed and successful authentication events.
- Analysing security logs through the Wazuh Dashboard.
- Understanding how SIEM platforms support security monitoring and incident investigation.

## 8. Conclusion

This hands-on experiment provided practical exposure to SSH authentication monitoring using Wazuh.

By generating authentication failures and examining successful login events, I learned how security events are collected, correlated through investigation, and presented as alerts within a SIEM platform.

This experiment is part of my ongoing journey towards developing practical Blue Team and SOC Analyst skills.

---

**Environment:** Personal Cybersecurity Home Lab  
**Platform:** Wazuh SIEM  
**Project Status:** Completed
