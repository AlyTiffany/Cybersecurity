# Microsoft Defender XDR – Password Spray Alert Tuning & Successful Logon Detection

## Overview

This project demonstrates a Microsoft Defender XDR detection strategy designed to reduce alert fatigue from persistent password-spray activity without losing visibility into a successful compromise.

A dormant account was being repeatedly targeted by distributed authentication attempts. Although the attempts were unsuccessful, the continued activity generated recurring password spray, malicious IP, and related security alerts.

Because the activity was persistent but unsuccessful, the known attack pattern was tuned to reduce unnecessary alert volume.

However, tuning those alerts introduced an important requirement:

> **If an authentication attempt against the account ever succeeds, it must still generate an immediate alert and response.**

To address this, I created a custom Microsoft Defender XDR detection that monitors the account specifically for successful authentication and automatically contains the account if one occurs.

---

## The Problem

The account was experiencing persistent password-spray activity from distributed malicious infrastructure.

The attacks were:

- Repeated
- Unsuccessful
- Generating recurring security alerts
- Creating unnecessary alert fatigue

Continuing to investigate effectively identical failed attempts provided diminishing security value.

### Alert Tuning

The known unsuccessful activity was therefore tuned in Microsoft Defender XDR.

This reduced repetitive alerts for an attack pattern that was already understood and consistently unsuccessful.

The tradeoff was that I needed to ensure the tuning did not create a visibility gap if the attacker's outcome changed.

---

## Detection Strategy

A separate custom detection was created for the targeted account.

The logic is intentionally simple:

```text
Targeted dormant account
        +
Successful authentication
        =
High-severity security event
```

Because the account is dormant and has no expected authentication activity, any successful authentication warrants investigation.

---

## KQL Detection

The custom detection uses the Microsoft Defender XDR `EntraIdSignInEvents` table.

```kql
EntraIdSignInEvents
| where AccountUpn =~ "REDACTED@domain.com"
| where ErrorCode == 0
| summarize arg_max(Timestamp, *) by AccountUpn
| project Timestamp, ErrorCode, ReportId, AccountUpn, IPAddress,
          Country, State, City, Application, LogonType, AccountObjectId
```

### Detection Logic

`ErrorCode == 0` identifies successful authentication.

`arg_max(Timestamp, *)` returns the most recent successful authentication for the account rather than returning every successful event.

`AccountObjectId` is retained so Microsoft Defender can perform automated remediation against the affected identity.

![Custom Detection Query](Custom%20Rule%20Alert%20Query.png)

---

## Alert Configuration

The custom detection generates a **High severity** alert if successful authentication is detected.

### Alert Title

```text
Successful Logon - {{AccountUpn}}
```

### Alert Description

```text
Successful logon detected for {{AccountUpn}} at {{Timestamp}} from {{IPAddress}}
```

This provides the affected account, authentication time, and source IP directly in the alert.

![Alert Configuration](Custom%20Rule%20Alert%20Title.png)

---

## Entity Mapping

The detection maps the affected identity and source IP into the resulting Defender alert.

### Impacted Asset

- **User:** `AccountUpn`

### Related Evidence

- **IP Address:** `IPAddress`

This allows Defender XDR to associate the detection with both the affected account and the network source involved in the authentication.

---

## MITRE ATT&CK Mapping

The detection is associated with:

- **Tactic:** Credential Access
- **Technique:** T1110 – Brute Force
- **Attack Pattern:** Password Spraying

The custom detection monitors for a successful authentication against an account already experiencing persistent password-spray activity.

---

## Automated Response

The account may be targeted outside normal IT operating hours.

An alert occurring overnight or during a weekend could therefore leave a successful attacker with access until IT staff were available to respond.

Because legitimate authentication to this dormant account is not expected, the detection was configured with automatic containment actions.

### Disable User

Automatically disables the affected account following detection.

### Reset User Authentication

Revokes the user's existing authentication state and requires authentication again.

Together, these actions prevent additional authentication and remove existing sessions while the event awaits investigation.

![Automated Response](Custom%20Rule%20Alert%20Auto.png)

---

## Completed Detection

The resulting custom detection provides a second layer of monitoring specifically for a change in attacker outcome.

![Completed Custom Detection](Custom%20Rule%20Alert%20Finished.png)

---

## Skills Demonstrated

- Microsoft Defender XDR
- Microsoft Entra ID
- Advanced Hunting
- Kusto Query Language (KQL)
- Alert Tuning
- Custom Detection Engineering
- Automated Incident Response
- Identity Threat Detection
- Authentication Log Analysis
- Entity Mapping
- MITRE ATT&CK Mapping
- Security Operations

---

## Key Takeaway

Alert tuning should reduce noise without creating blind spots.

In this case, repeated unsuccessful password-spray attempts were well understood and provided diminishing value as individual alerts. Tuning that activity reduced alert fatigue, but also required a control capable of detecting if the attacker's outcome changed.

The resulting custom detection shifts attention from repeated **attempts** to the event that materially changes the risk:

**Successful authentication.**

If that occurs, Microsoft Defender XDR alerts immediately and automatically contains the affected account until the event can be investigated.
