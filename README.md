# ChiaoAn Joanne Chuang

**Aspiring SOC Analyst | Cybersecurity**

---

## About Me
I have a background in Information Technology Management
with a specialization in Cybersecurity.

I am particularly interested in threat detection,
security monitoring, and incident investigation. 

My current goal is to become a SOC Analyst and
strengthen my technical skills through hands-on labs,
log analysis, and real-world security scenarios.

---

## Education
- Central Washington University
- B.S. in Information Technology Management
- Cybersecurity Specialization

---

## Technical Skills

| Category | Tools & Skills |
| --- | --- |
| Security Monitoring | OpenSearch, Suricata |
| Network Analysis | Wireshark, PCAP Analysis |
| Security Operations | Log Analysis, Alert Triage |
| Programming (Learning) | Python |
| Operating Systems | Windows |

---

## Academic Projects

### Network Security and Traffic Analysis

**Central Washington University**

- Practiced security monitoring using OpenSearch.
- Analyzed Suricata security alerts.
- Examined DNS queries and network traffic.
- Performed PCAP analysis using Wireshark.
- Investigated potential false positives.

**Tools:** OpenSearch, Suricata, Wireshark

---

## SOC Investigation Labs

A collection of simulated cybersecurity incidents
designed to develop practical SOC analyst skills.

### Case 001 – Account Compromise Investigation

| Information | Details |
| --- | --- |
| Case ID | SOC-001 |
| Category | Account Compromise |
| Severity | High |
| Difficulty | Beginner |
| Environment | Simulated |
| Analysis Method | Manual Log Analysis |
| Status | Analysis Completed |

#### Scenario

An employee account showed multiple failed login
attempts followed by a successful login from an
unfamiliar device and geographic location.

#### Investigation Findings

- Four failed login attempts followed by a successful login.
- Successful logins from Russia and the United States
  within two minutes.
- Login from an unrecognized Windows device.
- Confirmed download of Employee_SSN.xlsx, indicating
  potential sensitive data exposure.
- Creation of an unauthorized email forwarding rule.
- Deletion of a security alert email.

#### Recommended Response Actions

- Disable the compromised account.
- Revoke active sessions.
- Review activity logs.
- Reset the account password.
- Enable multi-factor authentication (MFA).
- Remove malicious email forwarding rules.

#### Skills Practiced

- Log Analysis
- Alert Triage
- Incident Response
- Threat Detection
- Incident Reporting

#### Lessons Learned

- Unusual login locations do not always indicate
  account compromise.
- VPN usage and device information should be
  investigated before confirming an incident.
- Resetting a password alone may not stop unauthorized
  email forwarding.
- Reviewing post-login activities is essential for
  identifying potential data exposure.
- Security incidents should be investigated using
  multiple sources of evidence.
