# YARA Detection Rules

### Custom YARA Rules for Detecting Malicious PDF, DOCX, JavaScript & DLL Files

> A hands-on malware detection lab demonstrating the creation, testing, and validation of custom YARA rules across multiple file types.

**Tools:** YARA · REMnux · Linux · Static Analysis · Malware Detection

---

## Project Overview

This project demonstrates the development of custom **YARA detection rules** for identifying suspicious and malicious files based on their unique characteristics.

Four different file types were analyzed:

| File Type         | Detection Techniques                       |
| ----------------- | ------------------------------------------ |
| **PDF**        | Magic bytes, header, metadata, file size   |
| **DOCX**       | Embedded strings and file signatures       |
| **JavaScript** | Repeated malicious string indicators       |
| **DLL**        | PE structure, imports, strings and imphash |

Each rule was tested from the command line in **REMnux**, with YARA's `-s` option used to validate the exact strings responsible for each detection.

---
DLL Detection

## Rule Development

The DLL rule combines **PE structure validation**, file size, an import hash, and suspicious strings.

### Detection Logic

```text
✓ Valid PE/MZ header
✓ File size < 1 MB
✓ Known imphash
✓ winmm.dll
✓ Delphi
✓ sndPlaySoundA
```

### YARA Rule

<img width="1185" height="298" alt="yara dll rule" src="https://github.com/user-attachments/assets/5d01f898-1864-464b-bf80-f01dfe1fa03a" />

### Successful Detection

```bash
yara dll-yara.yar ../Malware/dll.malware
yara -s dll-yara.yar ../Malware/dll.malware
```

<img width="691" height="236" alt="yara dll rule run" src="https://github.com/user-attachments/assets/bccc89d8-e7f3-4561-a9e6-421eb1222601" />

The rule successfully identifies the sample as `DLL_LAB`. Using `-s` also confirms the individual indicators responsible for the detection.

---

# DOCX Detection

## Rule Development

The document rule searches for a combination of indicators found during analysis of the supplied document.

### Detection Logic

```text
✓ File signature
✓ EUAYKIYBPAX
✓ rundll32
```

The rule requires **all indicators to match**, increasing the specificity of the detection.

### YARA Rule

<img width="543" height="244" alt="yara docx rule" src="https://github.com/user-attachments/assets/be0190a4-bc07-4ce0-9270-10e83d3d6ca9" />

### Successful Detection

```bash
yara doc-yara.yar ../Documents/Document-lab.docx
yara -s doc-yara.yar ../Documents/Document-lab.docx
```

<img width="770" height="182" alt="yara docx rule run" src="https://github.com/user-attachments/assets/1722d1ab-7425-4070-be31-7c43853179ba" />

YARA successfully identifies the sample as `DOCUMENTS_LAB` and reports the offsets where each indicator was found.

---

# JavaScript Detection

## Rule Development

The JavaScript rule was designed around a string indicator discovered within the malicious JavaScript sample.

### Indicator

```text
militarysnore
```

### Successful Detection

```bash
yara java-yara.yar ../Javascript/Javascript-lab.js
yara -s java-yara.yar ../Javascript/Javascript-lab.js
```

<img width="740" height="299" alt="yara js rule run" src="https://github.com/user-attachments/assets/99d52e05-1465-407b-9324-ce608f1b30b8" />

The `-s` output reveals multiple occurrences of the indicator throughout the file, confirming exactly why the rule triggered.

---

# 📄 PDF Detection

## Rule Development

The PDF rule combines several characteristics rather than relying on a single string.

### Detection Logic

```text
✓ PDF-1.5 header
✓ PDF magic bytes
✓ Creator metadata
✓ Expected length value
✓ File size < 100 KB
```

### YARA Rule

<img width="888" height="242" alt="yara pdf rule" src="https://github.com/user-attachments/assets/7466500e-ce81-4f3e-8cbb-8a7d65804bb4" />

### Successful Detection

```bash
yara mydfir-pdf-yara.yar ../PDF/PDF-lab.pdf
yara -s mydfir-pdf-yara.yar ../PDF/PDF-lab.pdf
```

<img width="707" height="184" alt="yara pdf using rule" src="https://github.com/user-attachments/assets/aa56a1d6-267a-4b9e-9695-69eecaf92ab5" />

The resulting output confirms the detection and shows the individual matching strings and their offsets.

---

# Validation Methodology

Each rule was tested in two stages.

**1. Confirm the rule detects the sample**

```bash
yara <rule> <sample>
```

**2. Display the indicators responsible for the match**

```bash
yara -s <rule> <sample>
```

This second step is particularly useful during rule development because it confirms that the rule is triggering on the **intended indicators** rather than matching unexpectedly.

---

# Skills Demonstrated

* YARA rule development
* Malware detection
* Static file analysis
* File signature identification
* PE analysis
* Import hash (`imphash`) detection
* String-based detection
* Rule condition development
* Linux / REMnux
* Detection validation and troubleshooting

---

# Key Takeaway

YARA rules can move beyond simple string matching by combining multiple characteristics of a file into a single detection condition.

In this lab, I used **file signatures, strings, metadata, file size, PE characteristics, and import hashes** to create rules tailored to different file types and then validated each rule against its target sample.

And I'd probably call the repo **`YARA-Detection-Lab`** rather than just `Yara`. It immediately tells someone looking at your GitHub what the project actually demonstrates.

