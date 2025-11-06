# Brute Force Incident Investigation Report

---

## Title

**Azure Sentinel Investigation: Brute Force Detection and Response**  
Date: November 05, 2025

---
## Incident Description

On November 05, 2025, our automated cloud security monitoring detected repeated failed attempts to log into several Azure-based virtual machines using Remote Desktop Protocol (RDP). The source of these attempts was a single external IP address, exhibiting classic brute-force attack behavior. Our security and SOC team initiated a thorough investigation using Microsoft Sentinel and Azure tools, determining the scope, timeline, and impact, and validated that no unauthorized access was successful. The timely detection and response ensured that the attack was neutralized with no disruption or loss of data.

---
## Tools & Technologies

- **Azure Portal**: Environment management
- **Azure Virtual Machines**: Target assets
- **Microsoft Sentinel (Log Analytics)**: SIEM, detection, alerting, and triage
- **KQL (Kusto Query Language)**: Investigation, searches, and pattern confirmation

---

## Tables Queried

- **DeviceLogonEvents**: For logon attempts, success/failure tracking by username, IP, and system.
- **DeviceNetworkEvents**: For network connection investigation (RDP/TCP/3389 validation).

---

## Investigation Steps

### 1. Analytics Rule Creation

**What was done:**  
Configured a Sentinel Scheduled Analytics Rule to detect ≥10 failed logons from the same remote IP to the same Azure VM within any 5-hour window (rule runs every 4 hours).  
**Why:**  
Early, high-signal brute force detection prevents credential compromise and allows for timely containment.
  
**_Analytics rule configuration/KQL setup in Sentinel_**

<img width="1301" height="756" alt="Screenshot 2025-11-05 145019" src="https://github.com/user-attachments/assets/36cb0c58-bde0-4d30-8471-85556e646512" />
<img width="1282" height="675" alt="Screenshot 2025-11-05 145109" src="https://github.com/user-attachments/assets/65693f13-2827-4ec6-a686-b8c29092d80b" />
<img width="1126" height="710" alt="Screenshot 2025-11-05 145522" src="https://github.com/user-attachments/assets/96756bff-6fb2-40c7-8ebd-b74542286d36" />
<img width="868" height="653" alt="Screenshot 2025-11-05 145742" src="https://github.com/user-attachments/assets/773b98f2-67d6-40bf-89f9-ad03f4251bdb" />
<img width="1006" height="736" alt="Screenshot 2025-11-05 145919" src="https://github.com/user-attachments/assets/fe62feef-a641-418e-ba64-7ba0fcd5985a" />
<img width="1125" height="633" alt="Screenshot 2025-11-05 150045" src="https://github.com/user-attachments/assets/82949d1f-73aa-4583-a2e5-59af17fca27d" />
<img width="947" height="765" alt="Screenshot 2025-11-05 150148" src="https://github.com/user-attachments/assets/7c925121-1ca5-487c-aebd-3d4fc769857a" />

---

### 2. Alert Review and Entity Mapping

**What was done:**  
Reviewed the triggered alert, automatically grouped into an incident. Noted entities:  
- Remote IP: `141.98.11.49`
- Device: `json-mde-tst` and others  
- Username: `user`  
- Port: 3389 (RDP)

**Why:**  
Rapid triage and entity context are critical for scoping and prioritization.
  
**_Sentinel alert or incident summary with entity mappings_**

<img width="1875" height="826" alt="Screenshot 2025-11-05 151123" src="https://github.com/user-attachments/assets/023404a6-287a-47be-b7e2-c4e34dfb3197" />
<img width="1850" height="825" alt="Screenshot 2025-11-05 151701" src="https://github.com/user-attachments/assets/e65e8367-c883-4cc3-a685-b5082650f2b4" />
<img width="401" height="566" alt="Screenshot 2025-11-05 152302" src="https://github.com/user-attachments/assets/1e429390-bece-4532-bade-b52f0cf66a65" />

---

### 3. Deep Dive: Failed Logons

**What was done:**  
Queried DeviceLogonEvents for failed logons using `AccountName`, `RemoteIP`, and `DeviceName`. Found 133 failures (reason: `InvalidUserNameOrPassword`) from the attacker IP, all within a narrow window.

**Why:**  
A pattern of repeated failures for the same account/IP combination is the textbook signature of a brute-force attempt.
  
**_Table of failed logons showing repeated attempts (KQL results)_**

<img width="1107" height="818" alt="Screenshot 2025-11-05 155526" src="https://github.com/user-attachments/assets/89cfe946-9420-40d8-bd72-fb1a532f7813" />



---

### 4. Successful Logon Search

**What was done:**  
Queried for successful logons from the same attacker IP in the same time frame; **no successful logons were found**.

**Why:**  
Confirming whether the brute-force attempt was successful changes the response from containment to a full incident with potential breach/compromise.
  
**_Result (empty or otherwise) showing successful logon search for attacker IP_**

<img width="1012" height="581" alt="Screenshot 2025-11-05 155316" src="https://github.com/user-attachments/assets/5bf71bb8-22d8-467a-8ba0-6a251941b197" />

---

### 5. Network Context

**What was done:**  
Validated that inbound network connections were accepted on RDP (TCP/3389) from the attacker IP to the VM.

**Why:**  
Confirms exposure and accessibility of the targeted services, reinforcing the attack path.
  
**_Network events displaying inbound RDP session attempts_**

<img width="1101" height="709" alt="Screenshot 2025-11-05 154553" src="https://github.com/user-attachments/assets/bbb5b8ec-3254-4243-81a1-47713b4470fe" />

---

### 6. Containment & Remediation Recommendations

**What was done:**  
- Escalated to L2 Analyst to conduct remediation steps:
  - Block IP `141.98.11.49` at the firewall/NSG.
  - Remove RDP from public access and restricted it to internal or VPN-only zones.
  - Conduct password reset and audit for the targeted account.
  - Verify account lockout thresholds and multi-factor authentication settings.

**Why:**  
These are standard, high-impact measures to immediately neutralize the threat and reduce the risk of recurrence or escalation.

---

## Key Findings

- **True Positive:** Confirmed brute-force attack using RDP, matching true adversarial behavior.
- **All attempts failed:** No evidence found of a successful logon or compromise for the `user` account.
- **Risk:** Infrastructure was unnecessarily exposed (public RDP).
- **Pattern:** Focused, repeated attempts in rapid succession from a single external IP.

---

## Incident Summary

Our security systems detected a series of malicious login attempts to cloud servers hosted in Azure, specifically targeting RDP access. Over 130 attempts from one suspicious external IP failed due to incorrect credentials. The attack was correctly identified and contained before any compromise could occur. No accounts or confidential data were accessed, and the targeted system remained secure throughout the incident. Firewall and remote access policies were updated immediately to block further attempts and reinforce access controls. This incident demonstrates the effectiveness of our proactive monitoring and our team’s rapid response, which successfully mitigated a potentially serious security risk.

---

