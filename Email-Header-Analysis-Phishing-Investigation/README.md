# Email-Header-Analysis-Phishing-Investigation
An investigation into a phishing email

# Findings

* **SPF:** SoftFail – the sending IP address (**183.56.179.169**) is not authorized to send email on behalf of **sasktel.net**.
* **DKIM:** Not configured.
* **DMARC:** Not configured.
* **Claimed Sender:** `p.chambers@sasktel.net`
* **Reply-To:** `agentcynthiajamescontact01@gmail.com`
* **Mail Server:** `mail.yobow.cn`
* **Sender IP Reputation:** Reported 9 times on AbuseIPDB.
* **VPN Check:** IPQualityScore identified the sender IP as **not** being a VPN endpoint.
* **Content Type:** `text/html`
* **Subject:** **Attention Dear Beneficiary**
* **Message-ID:** `20231206125957.6414E20EB5FD@mail.yobow.cn`

---

# Investigative Summary

A suspicious email claiming to originate from **SaskTel** was analyzed using its email headers and supporting threat intelligence sources. Multiple indicators suggested the sender address had been spoofed, including a failed SPF check, the absence of both DKIM and DMARC, and the use of a Reply-To address that redirected recipients to an unrelated Gmail account. The message originated from infrastructure associated with **mail.yobow.cn** in China rather than legitimate SaskTel mail servers. Reputation checks also showed previous abuse reports for the sender IP address, increasing confidence that the email was malicious.

---

# Who

**Claimed Sender**

* `p.chambers@sasktel.net`

**Reply-To Address**

* `agentcynthiajamescontact01@gmail.com`

**Individuals Referenced**

* Cynthia R. James – `agentcynthiajamescontact01@gmail.com`
* Mr. John Williams – `dr.philipmaxwell303@gmail.com`

---

# What

The email appears to be a phishing attempt impersonating **SaskTel**. Authentication mechanisms expected from a legitimate sender were either missing or failed validation, while recipients were instructed to contact unrelated Gmail addresses instead of the claimed sender.

---

# When

**Email Date**

* Wednesday, December 6, 2023
* 05:00:12 -0800

---

# Where

**Sending IP Address**

* 183.56.179.169

**Mail Server**

* `mail.yobow.cn`

**Root Domain**

* `yobow.cn`

**Country**

* China

The domain **sasktel.net** was registered on **April 5, 2000**, while the mail server utilized infrastructure associated with **yobow.cn**, creating a mismatch between the claimed sender and the actual sending infrastructure.

---

# Why

The investigation was conducted to determine whether the email was legitimate or part of a phishing campaign. Several factors supported a phishing assessment:

* SPF SoftFail indicating unauthorized sending infrastructure.
* No DKIM signature.
* No DMARC policy.
* Reply-To address differed from the claimed sender.
* Sender IP had previous abuse reports.
* Sending infrastructure did not align with the claimed organization.

---

# How

The investigation consisted of examining the email headers and validating the information against public intelligence sources.

The following artifacts were analyzed:

* SPF authentication results.
* DKIM and DMARC configuration.
* Sender IP address.
* Mail server and root domain.
* Return-Path and Reply-To fields.
* Message-ID.
* Content-Type.
* Domain registration information.
* AbuseIPDB reputation data.
* VirusTotal.
* urlscan.io.
* IPQualityScore VPN detection.

---

# Recommendations

Based on the findings, the following actions are recommended:

1. Block or monitor the sender IP address and associated domain.
2. Search the organization's mail environment to identify other recipients of the email.
3. Determine whether any users replied to the message or interacted with any embedded links or attachments.
4. Notify affected users and advise them not to respond to the listed email addresses.
5. Add the identified indicators of compromise (sender IP, mail server, Reply-To address, and subject line) to email filtering and threat detection systems.
6. Continue monitoring for additional phishing attempts using similar infrastructure or sender impersonation techniques.

