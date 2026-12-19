# SOC-001 – Investigation Analysis

## 1. Initial Alert

On December 19, 2026, a security alert was triggered
by multiple failed login attempts targeting Jessica's
account.

The suspicious activity began at 09:01, with four
consecutive failed login attempts originating from
Russia, followed by a successful login at 09:05.

## 2. Authentication Log Analysis

### Suspicious IP Address

The suspicious IP address was 203.0.113.25.

Four consecutive failed login attempts were recorded
between 09:01 and 09:04, followed by a successful
login at 09:05.

This pattern may indicate a password-guessing attack.

### Impossible Travel

A second successful login was recorded from the
United States at 09:07, only two minutes after
the successful login from Russia.

This geographic discrepancy raised concerns about
potential unauthorized access.

### Possible Explanations

- VPN usage.
- Inaccurate IP geolocation.
- Account compromise.

### Additional Verification

I would contact Jessica to verify the following:

- Whether she had recently traveled abroad.
- Whether she was using a VPN.
- Whether she recognized the login device.
- Whether she authorized the login activity.

## 3. User Activity Analysis

### Sensitive Data Exposure

At 09:06, the suspicious account activity included
access to the payroll folder.

At 09:07, a file named Employee_SSN.xlsx was
downloaded.

The file may contain employees' Social Security
numbers (SSNs), creating a potential risk of
identity theft and unauthorized data exposure.

### Unauthorized Email Forwarding

At 09:08, an email forwarding rule was created
to forward all incoming emails to an unauthorized
external email address.

This rule could allow the attacker to receive
confidential information without Jessica's knowledge.

### Defense Evasion

At 09:09, a security alert email was deleted.

This action may indicate an attempt to avoid
detection and conceal unauthorized activity.

### Continuing Risk

The malicious forwarding rule may remain active
even after a password reset.

The rule must be reviewed and removed to prevent
further unauthorized email forwarding.

## 4. Incident Timeline

| Time | Source IP | Event |
| --- | --- | --- |
| 09:01 | 203.0.113.25 | Failed login |
| 09:02 | 203.0.113.25 | Failed login |
| 09:03 | 203.0.113.25 | Failed login |
| 09:04 | 203.0.113.25 | Failed login |
| 09:05 | 203.0.113.25 | Successful login |
| 09:06 | 203.0.113.25 | Accessed payroll folder |
| 09:07 | 203.0.113.25 | Downloaded Employee_SSN.xlsx |
| 09:07 | 198.51.100.18 | Successful login |
| 09:08 | 203.0.113.25 | Created email forwarding rule |
| 09:09 | 203.0.113.25 | Deleted security alert email |
| 09:10 | 203.0.113.25 | Logged out |

### Log Correlation Findings

Two different IP addresses generated activity
under the same account at 09:07.

This suggests potential concurrent access by
the legitimate user and an unauthorized party.

Further investigation is required to determine
how the unauthorized access was obtained.

## 5. Indicators of Compromise (IOCs)

| Indicator Type | Value |
| --- | --- |
| Suspicious IP Address | 203.0.113.25 |
| Unauthorized Forwarding Address | attacker@example.com |

### Additional Investigation Context

| Category | Value |
| --- | --- |
| Source Country | Russia |
| Operating System | Windows 11 |
| Browser | Firefox |
| Known Device | No |

## 6. Risk Assessment

### Severity: High

### Potential Impact

- Employee identity theft.
- Financial fraud.
- Exposure of confidential business information.
- Unauthorized access to sensitive employee data.
- Continued email data exposure.

### Severity Justification

The incident was classified as High severity due
to suspected account compromise, potential exposure
of employee SSNs, and unauthorized email forwarding.

The full extent of the data exposure remains
unknown. There is currently no confirmed evidence
of widespread compromise or major business disruption.

### Escalation Criteria

The incident may be escalated to Critical if
further investigation confirms:

- Large-scale sensitive data exposure.
- Compromise of privileged accounts with extensive access.
- Significant financial losses.
- Widespread operational disruption.

## 7. Investigation Conclusion

Based on the available evidence, Jessica's account
was likely compromised.

Multiple failed login attempts followed by a successful
login from 203.0.113.25, suspicious geographic activity,
and an unrecognized device indicate potential
unauthorized access.

The download of Employee_SSN.xlsx and the creation
of an unauthorized email forwarding rule further
support this conclusion.

The deletion of a security alert email suggests
a possible attempt to avoid detection.

### Recommended Actions

- Temporarily disable the affected account.
- Revoke all active sessions.
- Reset the account password.
- Enable multi-factor authentication (MFA).
- Remove unauthorized email forwarding rules.
- Investigate the extent of potential data exposure.
- Monitor the account for further suspicious activity.

### Final Classification

- Classification: Likely True Positive
- Severity: High
- Incident Type: Account Compromise
- Data Exposure: Potentially exposed, pending verification
