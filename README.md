# Phishing Email Analysis (SOC Analyst Project)

## Overview
This project demonstrates a complete Level 1 SOC Analyst phishing investigation. It covers raw email header inspection, authentication verification, OSINT threat intelligence, and Indicator of Compromise (IoC) extraction to confirm and remediate a credential-harvesting attempt.

---

## 1. Technical Header Analysis
Using **MXToolbox Email Header Analyzer**, the raw email headers were inspected to trace the true origin of the message:

* **Display Name / From:** Netflix Billing Support (`billing@netflix.com`)
* **Actual Return-Path:** `bounce-992@update-server-login.xyz`
* **Originating Server & IP:** `mail.update-server-login.xyz` (`185.220.101.42`)
* **Blacklist Status:** Flagged (Red X) on MXToolbox relay check
* **Authentication Results:** 
  * **SPF:** `FAIL` (Sender IP is not authorized to send for `netflix.com`)
  * **DKIM:** `NONE` (No cryptographic signature present)
  * **DMARC:** `FAIL` (`p=REJECT`)

![MXToolbox Email Header Analysis](header-check.png)

---

## 2. Threat Intelligence & Extracted IoCs
The extracted network indicators were analyzed safely using **AbuseIPDB** without interacting with the malicious infrastructure:

* **Malicious URL (Defanged):** `hxxp://netf1ix-account-verify[.]xyz/login`
* **Sender IP Address:** `185.220.101.42`
* **Return-Path Domain:** `update-server-login[.]xyz`

### AbuseIPDB Reputation Findings
* **Abuse Confidence Score:** **100% Critical** (7,183 reports across 725 distinct reporters)
* **Infrastructure Type:** **Tor Exit Node** (`tor-exit-42.for-privacy.net` | ASN `AS60729`)
* **ISP / Location:** Network for Tor-Exit traffic — Berlin, Germany

Legitimate organizations such as Netflix do not send transactional billing emails through anonymized Tor exit nodes, confirming malicious spoofing.

![AbuseIPDB IP Reputation Check](ip-check.png)

---

## 3. Social Engineering Red Flags
* **False Urgency:** Pressures the recipient to update billing details within **12 hours** to prevent permanent account suspension.
* **Generic Greeting:** Addresses the recipient as *"Dear Customer"* rather than using an account holder's name.
* **Typosquatting / Lookalike Domain:** Uses the number `1` instead of the letter `l` (`netf1ix-account-verify[.]xyz`) to impersonate the official Netflix domain.

---

## 4. Recommended Remediation & Containment
1. **Email Gateway Block:** Block the sender domain (`update-server-login.xyz`) and originating IP (`185.220.101.42`) at the Secure Email Gateway (SEG).
2. **Network / Proxy Block:** Add `netf1ix-account-verify[.]xyz` to the corporate DNS sinkhole and web proxy blocklist.
3. **Mailbox Purge:** Search internal mail logs for the subject line (`URGENT: Your Netflix Subscription is On Hold - Update Payment`) and purge any matching messages from user inboxes.
4. **User Awareness:** Notify affected users not to interact with the message and reset credentials if any user clicked the link.
