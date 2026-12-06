# SSH Brute-Force Detection

## 1. Objective
To understand how Wazuh detects repeated SSH authentication failures and generates security alerts.

## 2. Lab Environment
- SIEM: Wazuh
- Server: Ubuntu
- Endpoint: Kali Linux
- Protocol: SSH

## 3. Experiment
Generated multiple SSH authentication failures in a controlled lab environment to simulate a brute-force attempt.

## 4. Detection
Wazuh successfully generated security alerts for the SSH authentication failures.

- **Rule ID:** 2502
- **Event Category:** SSH authentication failure
- **Detection Platform:** Wazuh SIEM

## 5. Investigation
Examined the generated alerts through the Wazuh Dashboard and explored the associated security events.

## 6. Learning Outcomes
- Understood how SSH authentication failures appear in security logs.
- Learned how Wazuh generates alerts based on detected events.
- Practised investigating authentication-related security alerts.

## 7. Conclusion
This experiment demonstrated how a SIEM platform can help monitor authentication activity and identify potentially suspicious login behaviour.

---

**Environment:** Personal cybersecurity home lab  

## 8. Evidence

### SSH Authentication Failure Alert Details

![SSH Rule 2502 Alert Details](../screenshots/ssh-rule-2502-alert-details.png)

### SSH Authentication Failure Events

![SSH Rule 2502 Events](../screenshots/ssh-rule-2502-events.png)

**Status:** Completed
