# AmazonPrime Phishing Email Analysis


 What is a Phishing Email? 

A **phishing email** is a fake message designed to trick you into:

- Clicking a dangerous link
 
- Giving personal information (resume, phone number, login credentials, bank details)  

- Downloading harmful attachments  

- Believing false claims (job offer, warnings, urgent alerts)

- Attackers make the email look professional so users trust it.

Phishing = **Deception + Social Engineering**

---


Screenshot of the Email Body



![Email Body](https://github.com/Kashif-Hussan/Phishing-Email-Analysis/blob/main/Screenshots/Screenshot%202026-12-14%20163550.png?raw=true)

### What we see in the screenshot:

- The title: **Amazon Prime**  
- Highlighted payment declined
- Big orange **Update Payment Now** button  
- Generic greeting: “Hello”

This looks convincing, but contains many red flags.


---

<h3 align="left">📩 Email Header Analysis</h3>

<p align="left">
  <img
    src="https://github.com/Kashif-Hussan/Phishing-Email-Analysis/blob/main/Screenshots/Screenshot%202026-12-14%20163550.png?raw=true"
    alt="Email Header Analysis"
    width="100%"
  />
</p>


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
- browserling.com
- Google Admin Toolbox
- Email Header Analyzer
- cyberchef
  
---

**Disclaimer:** This is a simulated phishing email created for educational and defensive cybersecurity training.
