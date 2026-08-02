# Wazuh SIEM Home Lab — SOC Detection Scenarios

A self-hosted SIEM home lab built with **Wazuh** to practice real alert generation, log analysis, and incident documentation as part of my Blue Team / SOC Analyst learning path.

## Architecture

- **Wazuh Manager**: Ubuntu Server 24.04 LTS, running in VirtualBox
- **Agent**: Wazuh Windows Agent, installed directly on my primary Windows 11 host rather than a separate VM — a deliberate adjustment from the typical two-VM setup, so I could monitor a real, actively-used endpoint instead of a throwaway test machine

## Challenges & Troubleshooting

Documenting the actual problems I hit, not just the happy path — this is closer to what real SOC/sysadmin work looks like than a clean tutorial.

**Wazuh dashboard install kept failing partway through**
From the very first attempt, the installation would disconnect or throw an error before the dashboard component finished setting up — on Ubuntu Server 24.04. This happened consistently across roughly 3–4 days of dedicated daily troubleshooting before I found the actual cause: the VM was under-provisioned.

| Resource | Before | After |
|---|---|---|
| Disk | 20 GB | 40 GB |
| RAM | 4 GB | ~7 GB |

Once resized, the installation completed cleanly from start to finish.

**No password on the Windows account**
The standard "fail the lock screen 5 times" brute-force test doesn't work without a password to get wrong. Worked around it by forcing a fresh authentication attempt instead of unlocking a session:
```
runas /user:%USERNAME% cmd
```
Typing any non-empty password against a blank-password account still produces a credential mismatch, so Windows logs it as a failed logon (Event ID 4625) — Wazuh doesn't care that the account has no real password, it only sees the failure.

**`ossec.conf` edits weren't taking effect**
Two separate issues stacked on top of each other:
1. Notepad was opened without Administrator rights, so Windows silently blocked writes to `Program Files`
2. "Save As" defaulted to *Text documents (\*.txt)*, which would have saved the file as `ossec.conf.txt` instead of overwriting the real config

Fixed by reopening Notepad as Administrator and explicitly setting "Save as type" to **All Files**, with the filename typed exactly as `ossec.conf`.

**Agent registered under the wrong name**
The Windows agent showed up in the dashboard as `agent-ubuntu-server` — a leftover default from initial testing, not something that identified the actual Windows host. Trying to fix this from the dashboard's Groups page failed with *"Agent only belongs to 'default' and it cannot be unassigned from this group."* Resolved it from the Manager directly:
```
sudo /var/ossec/bin/manage_agents
```
(Remove option, by agent ID), then re-deployed the agent from the dashboard with a correct, descriptive name.

## Scenario 1 — Brute-Force Authentication Attempt

**Goal:** simulate repeated failed logon attempts and confirm Wazuh detects them from the Windows Security Event Log.

**Method:**
```
runas /user:%USERNAME% cmd
```
Repeated 5 times, entering an incorrect password each time.

**Result:**

| Field | Value |
|---|---|
| rule.id | 60122 |
| rule.description | Logon Failure - Unknown user or bad password |
| rule.level | 5 |
| Windows Event ID | 4625 |

**MITRE ATT&CK:** T1110 — Brute Force

![Brute-force alert in Wazuh dashboard](01-brute-force-alert.png)

## Scenario 2 — File Integrity Monitoring (FIM)

**Goal:** detect unauthorized file creation, modification, and deletion inside a monitored directory — the same underlying mechanism used in production to catch ransomware activity or unauthorized config changes.

**Method:** added a custom monitored directory to the agent's `syscheck` block:
```xml
<directories realtime="yes">C:\Users\a\Desktop\wazuh-test</directories>
```
Created a test file, modified it, then deleted it.

**Result:**

| Field | Value |
|---|---|
| rule.id | 550 / 553 |
| rule.description | Integrity checksum changed / File deleted |
| rule.level | 7 |

![File Integrity Monitoring events in Wazuh dashboard](02-FIM-event.png)

## What I'd Do Next

- Rename the agent to something even more descriptive
- Add VirusTotal integration + an EICAR test file to trigger malware-detection alerts
- Expand beyond a single endpoint — bring a second monitored host into the lab

## Skills Demonstrated

`SIEM Deployment` `Log Analysis` `Windows Event Logs` `File Integrity Monitoring` `MITRE ATT&CK Mapping` `Linux Administration` `Troubleshooting`
