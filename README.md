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

