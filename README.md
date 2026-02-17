
# Wazuh SOC Home Lab – Windows Agent Installation & Troubleshooting

## Project Overview
This project documents my hands-on SOC home lab experience using Wazuh SIEM.
The main objective of this lab is to install the Wazuh Windows agent,
troubleshoot real-world issues, and validate agent-to-manager connectivity.

This project helped me understand SOC-level troubleshooting, log analysis,
and SIEM alert validation.

---

## Lab Architecture
- Wazuh Manager : Linux
- Endpoint      : Windows 10 / Windows 11
- Attacker VM   : Kali Linux
- SIEM Tool     : Wazuh

---

## Tools & Technologies Used
- Wazuh SIEM
- Windows PowerShell
- Kali Linux
- Event Viewer
- GitHub

---

## Windows Wazuh Agent Installation

### Step 1: Download Agent
- Downloaded the Wazuh Windows Agent (.msi) from the official Wazuh website

### Step 2: Install Agent
- Installed the agent using PowerShell with Administrator privileges

Example command:
msiexec /i wazuh-agent-4.14.3-1.msi /q WAZUH_MANAGER=MANAGER_IP

---

## Agent Configuration

Configuration file location:
C:\Program Files (x86)\ossec-agent\ossec.conf

Configured the following:
- Wazuh Manager IP address
- Port: 1514
- Protocol: TCP
- Windows Event Logs (Security, System, Application)

---

## Issues Faced & Troubleshooting

### Issue 1: Access is denied (System error 5)
Cause:
- PowerShell was not opened as Administrator

Fix:
- Re-opened PowerShell using "Run as Administrator"

---

### Issue 2: Downloads path not found
Cause:
- MSI file was located inside OneDrive Downloads

Fix:
- Used the correct path:
  C:\Users\<username>\OneDrive\Downloads

---

### Issue 3: msiexec command not recognized
Cause:
- Incorrect command syntax

Fix:
- Used correct msiexec syntax with proper spacing and quotes

---

### Issue 4: Wazuh service not starting
Error:
- The service did not report an error (NET HELPMSG 3534)

Fix:
- Verified service status
- Updated Manager IP in ossec.conf
- Started the service manually

Service verification command:
Get-Service wazuh

Status confirmed as Running.

---

## Attack Simulation (Lab Environment)

- Simulated authentication failures from Kali Linux
- Objective was to test detection and alert generation
- Focus was on detection and analysis, not exploitation

---

## Detection & Monitoring

- Windows Security logs collected successfully
- Failed login attempts detected
- Alerts observed in Wazuh Dashboard
- Agent-to-manager communication verified

---

## Learning Outcomes
- Practical experience with Wazuh SIEM
- Windows agent troubleshooting skills
- Understanding Windows services and permissions
- SOC-style problem-solving approach
- Log analysis and alert validation

---

## Future Enhancements
- Sysmon integration
- Custom Wazuh rules
- Active Response configuration
- Additional Linux agents

---

## Disclaimer
This project was created strictly for educational and learning purposes
in a controlled lab environment.

---

## Author
Luqman S M
SOC & Cybersecurity Enthusiast
