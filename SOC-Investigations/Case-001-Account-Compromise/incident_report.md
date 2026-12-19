# Security Incident Report

## Incident Information

| Field | Details |
| --- | --- |
| Incident ID | SOC-001 |
| Report Date | December 19, 2026 |
| Analyst | ChiaoAn Joanne Chuang |
| Incident Type | Account Compromise |
| Severity | High |
| Affected User | Jessica |
| Department | Accounting |
| Classification | Likely True Positive |
| Environment | Simulated |
| Status | Investigation Completed |

---

## 1. Executive Summary

On December 19, 2026, a suspected account compromise
was detected involving Jessica's accounting department
account.

The suspicious activity included multiple failed login
attempts followed by a successful unauthorized login,
a sensitive file download, and the creation of an
unauthorized email forwarding rule.

The incident may result in identity theft, financial
fraud, and confidential data exposure.

The incident was classified as High severity due to
the potential exposure of sensitive employee information.

## 2. Incident Timeline

| Time | Event |
| --- | --- |
| 09:01–09:04 | Four failed login attempts |
| 09:05 | Suspicious successful login |
| 09:06 | Payroll folder accessed |
| 09:07 | Employee_SSN.xlsx downloaded |
| 09:07 | Login from known corporate IP |
| 09:08 | Unauthorized forwarding rule created |
| 09:09 | Security alert email deleted |
| 09:10 | Suspicious session logged out |

## 3. Impact Assessment

### Confidentiality

Potential exposure of employee Social Security
numbers (SSNs) and confidential business emails
may lead to identity theft and financial fraud.

### Integrity

An unauthorized email forwarding rule was created,
and a security alert email was deleted.

These actions compromised the integrity of the
mailbox configuration and its contents.

### Availability

No evidence of service disruption or loss of
account availability was identified during
the investigation.

### Overall Risk

High – Potential exposure of sensitive employee
information and continued unauthorized email forwarding.

## 4. Key Findings

### Confirmed Evidence

- Four consecutive failed login attempts.
- Successful login from a suspicious IP address.
- Two successful logins from different countries
  within two minutes.
- Unauthorized email forwarding rule creation.
- Download of Employee_SSN.xlsx.
- Deletion of a security alert email.

### Unconfirmed Hypotheses

- The attacker may have obtained stolen credentials.
- A password-guessing attack may have occurred.
- The email deletion may have been an attempt
  to avoid detection.
- Sensitive employee information may have been exposed.

Further investigation is required to confirm the
initial access method and extent of data exposure.

## 5. Recommended Containment and Remediation

### Containment

- Temporarily disable the affected account.
- Revoke all active sessions.
- Temporarily block the suspicious IP address
  if appropriate.
- Preserve relevant logs and evidence.

### Remediation

- Reset the compromised account password.
- Remove unauthorized email forwarding rules.
- Review and remove suspicious mailbox settings.
- Enable multi-factor authentication (MFA).
- Verify account security before restoring access.

## 6. Prevention Recommendations

- Enforce multi-factor authentication (MFA)
  for all employee accounts.

- Implement monitoring and alerts for
  suspicious authentication activities.

- Restrict unauthorized external email forwarding.

- Provide regular security awareness training
  for employees.

- Apply the Principle of Least Privilege (PoLP)
  to sensitive systems and employee data.

- Regularly review account permissions and
  mailbox configurations.

## 7. Conclusion

The investigation identified strong evidence of
account compromise involving Jessica's account.

Suspicious authentication activity, unauthorized
email forwarding, and the download of a potentially
sensitive file indicate a significant security risk.

Further investigation is required to determine:

- The initial method of unauthorized access.
- The extent of sensitive data exposure.
- Whether additional accounts were affected.
- Whether unauthorized emails were forwarded.
- Whether any remaining threats exist.

Incident closure is not recommended until the
remaining risks have been assessed and appropriate
remediation has been verified.

### Final Incident Status

- Severity: High
- Classification: Likely True Positive
- Status: Pending Further Investigation
