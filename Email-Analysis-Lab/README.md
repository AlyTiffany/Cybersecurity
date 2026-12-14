# Investigation – Email Analysis Lab Report

## Findings

**Time:** 2026-06-18 14:28:32 MST  
**Domain(s):** @microapple.com, @pashter.com  
**Filename:** A Hope to CoCanDa.eml  
**SHA256 Hash:** `324bce4c780335b24d7ade48b3a6c734589576f18aa902e433ff398975e27cdc`

---

# Investigation Summary

At **2026-06-18 14:28:32 MST**, the user at **themajoronearth@gmail.com** received an email from an unknown sender. The email was encoded using **Base64** and contained an attachment. Although the attachment appeared to be a **PDF**, investigation revealed it was actually a **ZIP archive**.

Inside the ZIP archive were:

- 2 visible files
  - 1 JPEG image
  - 1 PDF document
- 1 hidden file
  - 1 XLSX spreadsheet

The XLSX spreadsheet contained information hidden within **Sheet 3** by using **white text on a white background**.

---

# Who

### User
- **themajoronearth@gmail.com**

### Actor
- **From:** billjobs@microapple.com
- **Reply-To:** negaja3921@pashter.com

---

# What

Investigation revealed the following:

- The email was sent using the **emkei.cz** email spoofing service.
- The **Reply-To** address differed from the **From** address.
- SPF validation failed.
- **google.com** does not designate **93.99.104.210** as a permitted sender for the domain.
- The attachment was disguised as a PDF but was actually a ZIP archive.

---

# When

**Time:** 2026-06-18 14:28:32 MST

---

# Where

The activity took place through the **google.com** email service.

---

# Why

The email appears to have been sent for the purpose of:

- Threatening the recipient
- Demanding ransom

---

# How

The threat actor:

1. Used **emkei.cz** to spoof the sender address.
2. Sent an email appearing to originate from **billjobs@microapple.com**.
3. Used a different **Reply-To** address (**negaja3921@pashter.com**) to redirect responses.
4. Concealed a ZIP archive as a PDF attachment.
5. Hid additional information within an XLSX file by placing white text on a white background in **Sheet 3**.

---

# Recommendations

1. Do not reply to the sender or the Reply-To address.
2. Block the sender address and associated domains.
3. Report the email as phishing/spam within the email client.
4. Retain the original email and attachment for forensic purposes.
5. Verify SPF, DKIM, and DMARC results for future suspicious emails.
6. Exercise caution with attachments that do not match their apparent file type.
7. Scan all extracted files with up-to-date antivirus and malware detection tools.
8. Educate users on identifying spoofed emails and social engineering techniques.
9. Monitor for additional emails originating from the same infrastructure or domains.
10. Document indicators of compromise (IOCs), including:
    - Sender address
    - Reply-To address
    - Source IP: `93.99.104.210`
    - Domains: `microapple.com`, `pashter.com`
    - SHA256 hash of the email file
```
