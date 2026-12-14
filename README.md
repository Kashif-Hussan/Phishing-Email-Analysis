# AmazonPrime Phishing Email Analysis
Phishing Email Investigation  
---

##  Email Header Analysis

| Field | Value |
|---|---|
| From | no-reply@amazon-support-secure.example |
| To | user@bargemohammedhafeez@gmail.com |
| Subject | Urgent: Your Amazon Prime Membership is on Hold |
| Return-Path | no-reply@amazon-support-secure.example |
| Message-ID | <training-sample-001@amazon-support-secure.example> |

##  Authentication Results

| Check | Result | Details |
|---|---|---|
| SPF | ❌ FAIL | Sender domain not authorized |
| DKIM | ❌ FAIL | No valid signature |
| DMARC | ❌ FAIL | Domain alignment failed |


## Suspicious Link Analysis

| Field | Details |
|---|---|
| Visible Link Text | Update Payment Now |
| Actual URL | `https://prime-update-account-secure.example/login?verify=update` |
| Domain | `prime-update-account-secure.example` |
| Claimed Brand | Amazon Prime |
| Verdict | Suspicious – Phishing Simulation |

### Why Is It Suspicious?

- Domain does not belong to Amazon.
- Uses a brand impersonation technique.
- Creates urgency around payment failure.
- Requests account verification.

##  Email Summary

- **Claimed Brand:** Amazon Prime
- **Sender Domain:** amazon-support-secure.example
- **Domain Mismatch:** Yes
- **Security Risk:** High


### Phishing Indicators

- Urgent payment failure notification.
- Threat of membership suspension.
- Suspicious sender domain.
- Generic greeting.
- Unexpected payment update link.

## Recommended SOC Response

1. Do not click suspicious links.
2. Inspect complete email headers.
3. Analyze URLs using a safe analysis environment.
4. Check sender reputation and domain registration.
5. Report and quarantine the email.
6. Block confirmed malicious indicators where appropriate.

## MITRE ATT&CK Mapping

- **T1566.002** – Spearphishing Link

## Tools Used

- MXToolbox
- VirusTotal
- URLScan.io
- Google Admin Toolbox
- Email Header Analyzer

---

**Disclaimer:** This is a simulated phishing email created for educational and defensive cybersecurity training.
