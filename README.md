# AmazonPrime Phishing Email Analysis
Phishing Email Investigation  
---

<h3 align="left">📩 Email Header Analysis</h3>

<p align="left">
  <img
    src="https://github.com/Kashif-Hussan/Phishing-Email-Analysis/blob/main/Screenshots/Screenshot%202026-12-14%20163550.png?raw=true"
    alt="Email Header Analysis"
    width="100%"
  />
</p>


## 📩 4. Email Header Analysis

The original email headers were examined to identify the sender, recipient, delivery information, and email authentication results.

### Extracted Email Headers

![Email Header Analysis](https://github.com/Kashif-Hussan/Phishing-Email-Analysis/blob/main/Screenshots/Screenshot%202026-12-14%20163550.png?raw=true)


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
