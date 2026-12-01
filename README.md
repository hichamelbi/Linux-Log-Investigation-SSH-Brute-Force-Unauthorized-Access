
**Linux Server Security Investigation**

In a simulated corporate environment, a Linux server has generated suspicious authentication activity. The security team suspects an SSH brute-force attack and possible unauthorized access.

My responsibility is to investigate the system logs, identify suspicious activity, correlate authentication events, and determine whether an attacker successfully gained privileged access.

---

# Linux Log Investigation

![Linux](https://img.shields.io/badge/Linux-Security-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Log%20Analysis-1679A7?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

## 1. Project Overview

This project demonstrates a practical Linux security investigation through authentication log analysis, suspicious login detection and incident investigation.

## 2. Incident Scenario

A Linux server has generated suspicious SSH authentication activity. Multiple failed login attempts indicate a potential brute-force attack.

The objective is to investigate the logs and determine whether unauthorized access occurred.

## 3. Investigation Objectives

- Analyze Linux authentication logs.
- Identify failed and successful SSH login attempts.
- Identify suspicious source addresses.
- Detect potential brute-force activity.
- Investigate targeted user accounts.
- Reconstruct the incident timeline.
- Provide security recommendations.

## 4. Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Linux Terminal | Log investigation |
| GitHub | Technical documentation |

Additional tools will be documented during the investigation.

## 5. Investigation Methodology

1. Initial log inspection.
2. Failed authentication analysis.
3. Suspicious source identification.
4. Targeted account identification.
5. Successful login investigation.
6. Incident timeline reconstruction.
7. Security recommendations.

## 6. Technical Investigation
### 6.1 Initial Log Inspection

The investigation began by examining the Linux log directory and identifying the authentication log file.

**Commands used:**

```bash
cd /var/log
ls -lh
ls -lh auth.log*
sudo wc -l auth.log
sudo head -n 10 auth.log
```

| Property | Finding |
| --- | --- |
| Operating System | Ubuntu Linux |
| Log Directory | /var/log |
| Log File | auth.log |
| File Size | 83 KB |
| Total Log Entries | 729 |

The initial inspection identified user account creation and group membership events. Further analysis is required to identify suspicious SSH authentication activity.

<img width="2869" height="1488" alt="Screenshot 1" src="https://github.com/user-attachments/assets/1a598c05-8619-41cf-b2cf-c7712bd8f618" />


### 6.2 Failed SSH Authentication Analysis

The authentication log was examined to identify failed SSH login attempts and potential brute-force activity.

**Commands used:**

```bash
sudo grep "Failed password" /var/log/auth.log
sudo grep -c "Failed password" /var/log/auth.log
sudo grep "Failed password" /var/log/auth.log | head -n 10
```

**Key Findings:**

- Identified 60 log lines matching the failed password search.
- Observed repeated SSH authentication failures on 21 August 2025.
- Identified multiple external source IP addresses.
- Observed authentication attempts targeting root and invalid user accounts.
- Detected activity consistent with potential SSH brute-force attacks.

The initial results include repeated-message records and require further filtering to determine the actual number of authentication failures.

Successful unauthorized access has not yet been confirmed.

<img width="1440" height="744" alt="02-failed-logins" src="https://github.com/user-attachments/assets/13e0b9a1-bdcf-4884-b495-3b8431687696" />

### 6.3 Successful SSH Login Investigation

The authentication logs were examined to determine whether any suspicious source successfully authenticated to the Linux server.

**Commands used:**

```bash
sudo grep 'sshd\[' /var/log/auth.log | grep "Accepted"

sudo grep 'sshd\[' /var/log/auth.log | grep -c "Accepted"

sudo grep 'sshd\[' /var/log/auth.log | grep "Accepted password"
```

**Investigation Results:**

| Property | Finding |
| --- | --- |
| Successful Authentication Records | 34 |
| Suspicious Source IP | 91.224.92.79 |
| Targeted Account | root |
| Authentication Method | Password |
| Successful Login Date | 2025-08-21 |
| Successful Login Time | 17:10:08 UTC |
| Previous Failed-Password Records | 6 |
| Recommended Incident Severity | High |

The investigation identified a successful root authentication from a source previously associated with repeated SSH authentication failures.

This correlation provides strong evidence of a potential successful SSH brute-force attack and privileged account compromise.

<img width="1440" height="640" alt="Screenshot 4" src="https://github.com/user-attachments/assets/d00a710a-c81a-4b7e-973e-60f441b6eb16" />

### 6.4 Incident Correlation and Session Investigation

The suspicious source was investigated further by correlating failed authentication events, successful authentication and SSH session activity.

**Commands used:**

```bash
sudo grep 'sshd\[' /var/log/auth.log | grep -F '[REDACTED_IP]'

sudo grep -F 'sshd[16876]' /var/log/auth.log

sudo grep 'sshd\[' /var/log/auth.log | grep 'session opened for user root'
```

The source IP address in the first command has been redacted for public documentation.

**Investigation Results:**

| Property | Finding |
| --- | --- |
| Suspicious Source | 91.224.92.xxx |
| Compromised Account | Suspected root account compromise |
| Failed Authentication Records | 6 |
| Failed Password Attempts Represented | 9 |
| Successful Authentication | Confirmed |
| Root Session | Confirmed |
| User ID | 0 |
| SSH Process ID | 16876 |
| Incident Severity | High |

The investigation confirmed successful root authentication from a source previously associated with repeated failed password attempts.

The successful authentication was immediately followed by the opening of a privileged root session.

<img width="1440" height="642" alt="Screenshot 5" src="https://github.com/user-attachments/assets/2f66bec2-46de-4961-8d92-72da53094382" />


### 6.5 Key Findings

- Initially inspected 729 Linux authentication log entries.
- Identified 58 SSH failed-password log records.
- Identified 11 unique source IP addresses associated with authentication failures.
- Detected activity consistent with SSH brute-force attacks.
- Correlated repeated authentication failures with a successful root login.
- Confirmed the opening of a privileged root session.

## 7. Potential Indicators of Compromise (IOCs)

| Indicator Type | Finding |
| --- | --- |
| Suspicious Source IP | 91.224.92.xxx |
| Affected Account | root |
| Authentication Protocol | SSH |
| Attack Technique | Suspected password brute force |
| Behavioral Indicator | Repeated failures followed by successful authentication |
| Session Privileges | UID 0 |
| Incident Date | 2025-08-21 |


## 8. Incident Timeline

All timestamps are in UTC.

| Timestamp | Observed Activity |
| --- | --- |
| 2025-08-21 16:34:04 | First observed failed SSH authentication in the search results |
| 2025-08-21 17:07:44 | Failed root authentication from the suspicious source |
| 2025-08-21 17:07:55 | Repeated root authentication failures |
| 2025-08-21 17:08:05 | Additional failed root authentication |
| 2025-08-21 17:10:08 | Successful root authentication |
| 2025-08-21 17:10:08 | Privileged root session opened |

## 9. Security Recommendations

### Immediate Response

- Isolate the affected server.
- Preserve authentication logs and forensic evidence.
- Terminate suspicious active SSH sessions.
- Reset potentially compromised credentials.
- Investigate post-compromise activities.

### Preventive Measures

- Disable direct root login over SSH.
- Disable password-based SSH authentication where feasible.
- Implement SSH key-based authentication.
- Configure Fail2ban or equivalent rate-limiting controls.
- Restrict SSH access using firewall rules.
- Implement centralized log monitoring and security alerts.

## 10. Conclusion

This investigation demonstrated how Linux authentication logs can be used to detect suspicious SSH activity and investigate potential system compromise.

The analysis identified repeated authentication failures from multiple external sources. Further correlation revealed successful root authentication and the opening of a privileged SSH session from a previously suspicious source.

The findings provide strong evidence of a likely successful SSH brute-force attack.

Additional forensic analysis would be required to determine the full impact of the incident.

**Recommended Incident Severity: High**

## 11. Skills Demonstrated

- Linux Security
- Linux Command-Line Operations
- Authentication Log Analysis
- SSH Brute-Force Detection
- Log Filtering and Data Extraction
- Security Event Correlation
- Incident Timeline Reconstruction
- IOC Identification
- Technical Documentation

## 12. References

- [TryHackMe - Linux Threat Detection 1](https://tryhackme.com/room/linuxthreatdetection1)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)

## Disclaimer

This project was conducted for educational and professional development purposes within an authorized cybersecurity training environment.

The findings are based on practical Linux log analysis. Network identifiers have been redacted for public documentation.
