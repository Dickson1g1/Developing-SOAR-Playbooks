```
 ██████╗ ███████╗██╗   ██╗███████╗██╗      ██████╗ ██████╗ ██╗███╗   ██╗ ██████╗ 
 ██╔══██╗██╔════╝██║   ██║██╔════╝██║     ██╔═══██╗██╔══██╗██║████╗  ██║██╔════╝ 
 ██║  ██║█████╗  ██║   ██║█████╗  ██║     ██║   ██║██████╔╝██║██╔██╗ ██║██║  ███╗
 ██║  ██║██╔══╝  ╚██╗ ██╔╝██╔══╝  ██║     ██║   ██║██╔═══╝ ██║██║╚██╗██║██║   ██║
 ██████╔╝███████╗ ╚████╔╝ ███████╗███████╗╚██████╔╝██║     ██║██║ ╚████║╚██████╔╝
 ╚═════╝ ╚══════╝  ╚═══╝  ╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═══╝ ╚═════╝ 

 ███████╗ ██████╗  █████╗ ██████╗      ██████╗ ██╗      █████╗ ██╗   ██╗██████╗ 
 ██╔════╝██╔═══██╗██╔══██╗██╔══██╗     ██╔══██╗██║     ██╔══██╗╚██╗ ██╔╝██╔══██╗
 ███████╗██║   ██║███████║██████╔╝     ██████╔╝██║     ███████║ ╚████╔╝ ██████╔╝
 ╚════██║██║   ██║██╔══██║██╔══██╗     ██╔═══╝ ██║     ██╔══██║  ╚██╔╝  ██╔══██╗
 ███████║╚██████╔╝██║  ██║██║  ██║     ██║     ███████╗██║  ██║   ██║   ██████╔╝
 ╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝     ╚═╝     ╚══════╝╚═╝  ╚═╝   ╚═╝   ╚═════╝ 

 ██████╗ ██╗      █████╗ ██╗   ██╗██████╗  ██████╗  ██████╗ ██╗  ██╗███████╗
 ██╔══██╗██║     ██╔══██╗╚██╗ ██╔╝██╔══██╗██╔═══██╗██╔═══██╗██║ ██╔╝██╔════╝
 ██████╔╝██║     ███████║ ╚████╔╝ ██████╔╝██║   ██║██║   ██║█████╔╝ ███████╗
 ██╔═══╝ ██║     ██╔══██║  ╚██╔╝  ██╔══██╗██║   ██║██║   ██║██╔═██╗ ╚════██║
 ██║     ███████╗██║  ██║   ██║   ██████╔╝╚██████╔╝╚██████╔╝██║  ██╗███████║
 ╚═╝     ╚══════╝╚═╝  ╚═╝   ╚═╝   ╚═════╝  ╚═════╝  ╚═════╝ ╚═╝  ╚═╝╚══════╝

   splunk soar · automated response · incident detection · threat containment
```

# Developing-SOAR-Playbooks

> A collection of Security Orchestration, Automation, and Response (SOAR)
> playbooks built in Splunk SOAR. Each playbook automates a real-world
> incident response workflow — from detection through containment,
> investigation, and remediation — reducing analyst response time and
> ensuring consistent, repeatable processes across the SOC.

---

## What is SOAR?

SOAR (Security Orchestration, Automation, and Response) platforms connect
your security tools and automate the repetitive, time-sensitive tasks that
analysts would otherwise perform manually. A **playbook** is the automated
workflow — a series of decision points, API calls, and actions that execute
in response to a specific type of alert or incident.

**Without SOAR:** An analyst receives a phishing alert, manually checks
VirusTotal, queries the SIEM, emails IT to disable an account, and
documents the case. This takes 20–45 minutes per incident.

**With a SOAR playbook:** The same workflow completes in under 60 seconds,
runs at 3am without waking anyone, and logs every action automatically.

---

## Playbooks in this repository

### 1. Phishing Email Response
Triggers on phishing alerts from the email gateway. Automatically:
- Extracts URLs and attachments from the suspicious email
- Submits indicators to VirusTotal and checks reputation scores
- Quarantines the email from all mailboxes if confirmed malicious
- Disables the recipient's account if credentials were entered
- Creates a Jira ticket with full evidence and timeline
- Notifies the affected user via Slack with remediation instructions

### 2. Brute Force / Credential Stuffing Detection
Triggers when Splunk detects > N failed login attempts from a single IP.
Automatically:
- Geolocates the source IP and checks against threat intel feeds
- Blocks the IP at the firewall if score exceeds threshold
- Checks if any login succeeded (potential account compromise)
- Forces password reset on affected accounts
- Escalates to Tier 2 if the source IP belongs to a known nation-state ASN

### 3. Malware Detonation & Containment
Triggers on endpoint detection events (CrowdStrike / Carbon Black alerts).
Automatically:
- Isolates the infected endpoint from the network immediately
- Pulls process tree, parent-child relationships, and file hashes
- Submits hashes to VirusTotal, Hybrid Analysis, and internal sandbox
- Blocks IOCs (hashes, IPs, domains) across all security controls
- Preserves a forensic memory image before remediation begins
- Opens a P1 incident ticket and pages the on-call analyst

### 4. Suspicious PowerShell Execution
Triggers on SIEM alerts for encoded PowerShell or LOLBin abuse.
Automatically:
- Decodes Base64 payloads and extracts commands
- Checks command patterns against MITRE ATT&CK technique library
- Kills the suspicious process if MITRE coverage confirms malicious
- Searches for lateral movement from the same host in the last 24h
- Correlates with recent authentication logs for the same user

### 5. Cloud IAM Anomaly Response (AWS)
Triggers on GuardDuty or CloudTrail anomaly findings.
Automatically:
- Revokes the flagged IAM credentials immediately
- Enumerates all API calls made by the compromised key (last 7 days)
- Checks for privilege escalation, data exfiltration, or resource creation
- Rolls back any unauthorized infrastructure changes via CloudFormation
- Notifies the key owner and their manager via email

### 6. Data Exfiltration Alert
Triggers on DLP alerts for large outbound data transfers.
Automatically:
- Captures a snapshot of the outbound connection details
- Queries the SIEM for all connections from the same source in 24h
- Blocks the destination IP at the proxy level
- Preserves network capture evidence for legal/HR proceedings
- Notifies the Data Protection Officer if PII is confirmed

---

## Platform

All playbooks are built on **Splunk SOAR** (formerly Phantom).

| Component | Detail |
|-----------|--------|
| Platform | Splunk SOAR (Community or Enterprise) |
| Playbook format | Visual playbook editor + Python custom functions |
| Integrations | VirusTotal, Jira, Slack, CrowdStrike, AWS GuardDuty, Active Directory, Palo Alto Firewall |
| SIEM | Splunk Enterprise Security |
| Trigger method | Alert action → SOAR event, or scheduled search |

---

## Repository structure

```
Developing-SOAR-Playbooks/
├── playbooks/
│   ├── phishing_response/
│   │   ├── playbook.json          # exported Splunk SOAR playbook
│   │   ├── README.md              # trigger conditions, actions, decisions
│   │   └── screenshots/           # playbook visual diagrams
│   ├── brute_force_response/
│   ├── malware_containment/
│   ├── powershell_investigation/
│   ├── cloud_iam_anomaly/
│   └── data_exfiltration/
├── custom_functions/
│   ├── decode_powershell.py       # Base64 decoder for PS payloads
│   ├── geoip_lookup.py            # IP geolocation helper
│   └── ioc_extractor.py           # Extract IOCs from email/log text
├── integrations/
│   └── README.md                  # how to configure each app connector
└── docs/
    ├── architecture.md             # how playbooks connect to your stack
    └── deployment.md               # how to import playbooks into Splunk SOAR
```

---

## How to import a playbook into Splunk SOAR

```bash
# 1. Navigate to Splunk SOAR web UI
#    Home → Playbooks → Import

# 2. Upload the playbook .json file from this repo

# 3. Configure your app connectors (VirusTotal API key, Slack webhook, etc.)
#    Administration → Apps → Configure

# 4. Set your trigger in Splunk ES:
#    Alert → Add Action → Run Playbook → select imported playbook

# 5. Test with a simulated event:
#    Splunk SOAR → Events → New Event → attach test data → run playbook
```

---

## Playbook design principles

Every playbook in this repo follows these rules:

- **Least privilege** — each action requests only the minimum permissions needed
- **Human-in-the-loop** — destructive actions (account disable, network isolation) prompt for analyst approval unless severity is P1
- **Evidence preservation** — all artifacts (screenshots, logs, hashes) are saved to the case before any remediation
- **Idempotent** — running a playbook twice does not create duplicate tickets or double-block IPs
- **Full audit trail** — every action, decision, and API response is logged in the case timeline

---

## Skills demonstrated

- SOAR platform architecture and playbook design
- Incident response automation (triage → containment → remediation)
- API integration — connecting security tools programmatically
- Decision-tree logic for conditional response based on threat severity
- Python custom functions within Splunk SOAR
- MITRE ATT&CK framework mapping for automated technique identification
- Alert fatigue reduction through dedup gating and confidence scoring

---

## License

MIT — for educational and authorised security operations use only.
