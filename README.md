# Thames Water Treatment Facility Cyberattack Investigation
### Network Traffic Analysis | Wireshark | TShark | Incident Response | OT Security

> [!WARNING]
> ## Security Notice – Read Before Downloading or Analysing PCAP Files
>
> The PCAP files associated with this investigation may contain suspicious, malicious, or otherwise untrusted network traffic. They are provided for cybersecurity investigation and analysis purposes only.
>
> **Do not open, execute, or analyse untrusted PCAP files directly on your personal or everyday operating system.**
>
> Before downloading or analysing any PCAP evidence:
>
> - Use an isolated virtual machine (VM) dedicated to cybersecurity analysis.
> - Kali Linux or another suitable security-analysis environment may be used.
> - Keep the analysis environment isolated from your personal devices and important networks.
> - Avoid sharing folders, clipboard access, or unnecessary host-system integrations with the analysis VM.
> - Do not execute files extracted from packet captures.
> - Treat all captured traffic, transferred files, scripts, and extracted artefacts as untrusted.
> - Take appropriate precautions before connecting the analysis environment to any network.
>
> **Important:** A virtual machine reduces risk but does not guarantee complete protection. Only analyse these files in an appropriately configured, isolated environment.
>
> By downloading or analysing the supplied evidence, you acknowledge that it is untrusted and must be handled responsibly.

---

Investigation Challenge
This repository includes a simulated cyberattack scenario involving the Thames Water Treatment Control System (WTCS).

Your task: Act as a cybersecurity analyst and investigate the supplied network traffic and supporting multimedia evidence.

Your investigation should aim to:
1. Identify suspicious network activity and unusual communication patterns.
2. Examine potential reconnaissance, exploitation and command-and-control indicators.
3. Investigate possible data-transfer activity and suspicious OT-related communications.
4. Assess whether the multimedia evidence may have been manipulated or used to spread misinformation.
5. Evaluate the potential impact on the confidentiality, integrity and availability of the system.
6. Recommend defensive measures and incident-response actions.
Challenge question: Based on the available evidence, what happened in the simulated incident, which indicators support your conclusions, and what steps would you recommend to protect the environment?

Important: This is a simulated case study, not a claim that Thames Water experienced the described attack.

## Overview

This project investigates a simulated cyberattack scenario involving the Thames Water Treatment Control System (WTCS), a critical infrastructure environment.

The investigation involved analysing network traffic using Wireshark and TShark to identify suspicious communication patterns, investigate potential attack indicators, and understand possible risks to Information Technology (IT) and Operational Technology (OT) systems.

The case scenario involved suspected cyber intrusion, suspicious data transfers, potential manipulation of industrial control communications, denial-of-service activity, and a coordinated disinformation campaign involving manipulated media and social media posts.

The investigation also included the development of a Bash-based defensive script to support basic network traffic analysis, IP address monitoring, IOC management, firewall rule application, and evidence export.

## Investigation Objectives

- Analyse network traffic and identify suspicious communication patterns.
- Investigate potential reconnaissance and scanning activity.
- Examine suspicious HTTP requests and file-transfer activity.
- Identify unusual command-and-control communication patterns.
- Review Modbus traffic for potentially unauthorised write-related activity.
- Investigate unusual UDP and LLMNR traffic.
- Examine manipulated media and disinformation-related evidence.
- Assess potential risks to confidentiality, integrity, availability, and operational safety.
- Develop defensive recommendations and an incident response approach.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Wireshark | Network packet inspection and protocol analysis |
| TShark | Command-line packet analysis and traffic filtering |
| Bash | Development of a defensive incident-response script |
| iptables | Firewall rule management |
| PCAP | Network traffic evidence |
| Modbus/TCP | Examination of industrial control communications |
| HTTP / FTP / DNS | Investigation of network communication patterns |

## Investigation Methodology

### 1. Network Protocol Analysis

The supplied PCAP file was examined using Wireshark and TShark to understand the network communication patterns.

The protocol hierarchy analysis identified several protocols, including:

- HTTP
- NBSS
- FTP
- Modbus
- NTP
- DNS
- mDNS
- LLMNR
- BJNP
- QUAKE3
- DPNET
- DATA

The presence of both IT and OT-related protocols provided an important starting point for investigating the simulated incident.

### 2. Reconnaissance Investigation

The traffic was examined for patterns consistent with network discovery and reconnaissance.

Areas investigated included:

- TCP SYN packets without corresponding ACK flags.
- Repeated connection attempts.
- IP address communication patterns.
- DNS query activity.
- Frequently communicating internal and external hosts.

These observations helped identify traffic requiring further investigation.

### 3. Exploitation and Suspicious HTTP Activity

HTTP traffic was examined to identify unusual requests and suspicious payloads.

The investigation identified:

- Suspicious HTTP POST requests involving a login endpoint.
- A payload containing a simulated phishing-related indicator.
- References to suspicious binary files.
- Requests involving credential-dump-themed filenames.

These artefacts were treated as indicators requiring investigation within the case scenario.

### 4. Command and Control (C2) Analysis

HTTP communication patterns were reviewed for possible command-and-control activity.

The investigation examined:

- Repeated HTTP requests.
- Unusual User-Agent values.
- Communication with suspicious external domains.
- Recurring communication patterns that could indicate beaconing behaviour.

### 5. FTP Activity and Potential Data Exfiltration

FTP traffic was examined for suspicious file-transfer activity.

The investigation identified upload-related records containing `STOR` commands and filenames following a `secret-chunk` naming pattern.

These observations raised concerns about possible unauthorised data transfers. However, packet-level artefacts alone should not be treated as definitive proof of successful data exfiltration.

### 6. Operational Technology (OT) Traffic Analysis

Modbus/TCP traffic was reviewed as part of the investigation into potential risks to industrial control communications.

A notable artefact contained the text:

`WRITE: ATTACK`

This was treated as a suspicious write-related indicator within the simulated case scenario.

The findings highlighted the importance of monitoring industrial control communications and maintaining appropriate separation between IT and OT environments.

### 7. Denial-of-Service Traffic Investigation

UDP and LLMNR traffic were examined for unusual patterns.

The investigation identified repeated traffic containing the text `FLOOD_DATA`, which was considered consistent with possible flooding or denial-of-service activity in the scenario.

### 8. Disinformation and Manipulated Media Analysis

The investigation also considered the psychological and public-trust aspects of the simulated incident.

The supplied multimedia evidence included:

- A fabricated news-style video.
- An alleged CCTV video depicting contamination.
- Social media posts claiming that the water supply had been contaminated.

The media was reviewed for inconsistencies, including visual irregularities, audio and lip-sync issues, unusual lighting and framing, metadata limitations, and repeated messaging patterns.

The findings highlighted how manipulated media and coordinated misinformation can increase public concern during a cyber incident.

## Key Investigation Findings

| Investigation Area | Observations |
|---|---|
| Network reconnaissance | Repeated SYN traffic and DNS activity requiring investigation |
| HTTP activity | Suspicious POST requests and unusual payload references |
| Command and control | Repeated HTTP communication and unusual User-Agent values |
| FTP traffic | Suspicious upload-related `STOR` records |
| OT communications | Modbus write-related traffic containing `WRITE: ATTACK` |
| Network availability | Unusual UDP and LLMNR traffic containing `FLOOD_DATA` |
| Disinformation | Manipulated video material and coordinated-looking social media content |

*These findings relate to the simulated case scenario and should not be interpreted as confirmation of a real-world attack against Thames Water.*

## Threat Assessment

The investigation considered potential risks across four main areas:

- **Safety:** Suspicious OT communications could present risks if industrial control systems were affected.
- **Availability:** Unusual network traffic could affect the responsiveness and availability of systems.
- **Confidentiality:** Suspicious FTP and HTTP activity raised concerns about possible unauthorised data transfers.
- **Public trust:** Manipulated media and misleading social media content could create confusion and undermine confidence in official communications.

## Threat Modelling – STRIDE

A STRIDE-based assessment was used to consider potential threats and defensive priorities.

| Threat Category | Investigation Focus | Defensive Priority |
|---|---|---|
| Spoofing | Suspicious login and communication activity | Strong authentication and access controls |
| Tampering | Modbus write-related activity | OT traffic monitoring and network segmentation |
| Repudiation | Integrity and traceability of evidence | Centralised logging and evidence preservation |
| Information Disclosure | Suspicious file-transfer activity | Secure protocols and access restrictions |
| Denial of Service | Unusual UDP and LLMNR traffic | Network monitoring and traffic controls |
| Elevation of Privilege | Suspicious credential-related artefacts | Least privilege and MFA |

## Defensive Bash Script

A Bash-based defensive script, `defensive-script.sh`, was developed to support selected incident-response activities.

### Implemented Features

- Checks for required dependencies, including TShark and iptables.
- Analyses a supplied PCAP file to extract IP address occurrences.
- Generates IP frequency statistics.
- Displays frequently communicating IP addresses.
- Supports manual addition and file-based import of IOC IP addresses.
- Applies configured firewall logging and blocking rules.
- Displays recent firewall log entries.
- Exports selected investigation files into a timestamped archive.

### Script Limitations and Safety Considerations

The script provides basic IP-frequency analysis; it does not independently determine whether an IP address is malicious.

IOC entries require manual review and validation before being used. Its firewall functionality changes host-level iptables rules and may block legitimate communications.

It is intended for controlled testing and defensive learning, not direct deployment on production or critical infrastructure systems without appropriate review, authorisation, testing, and rollback procedures.

## Recommended Defensive Measures

Based on the investigation, the following measures were identified as important priorities:

1. **IT/OT Network Segmentation:** Maintain separation between enterprise IT networks and operational control environments.
2. **Access Management:** Apply multi-factor authentication and least-privilege access.
3. **Secure Communications:** Replace insecure legacy communication methods with appropriately protected alternatives.
4. **OT Monitoring:** Monitor industrial control communications for unusual or unauthorised activity.
5. **Network Detection:** Use appropriate IDS/IPS and centralised monitoring to identify suspicious traffic.
6. **Incident Response:** Preserve evidence and follow a structured identification, containment, eradication, and recovery process.
7. **Disinformation Response:** Use verified public communication channels and preserve suspicious media for further examination.

## Skills Demonstrated

- Network traffic analysis
- Wireshark and TShark
- PCAP investigation
- Network protocol analysis
- TCP, UDP, DNS, HTTP and FTP traffic examination
- Modbus/TCP traffic investigation
- Suspicious activity identification
- IOC management
- Bash scripting
- Basic firewall rule management
- Incident response planning
- STRIDE threat modelling
- Digital evidence handling
- Disinformation and manipulated media analysis
- IT/OT security awareness

## Suggested Repository Structure

```text
thames-water-cyberattack-investigation/
│
├── README.md
│
├── scripts/
│   └── defensive-script.sh
│
├── screenshots/
│   ├── protocol-hierarchy.png
│   ├── reconnaissance-analysis.png
│   ├── http-traffic-analysis.png
│   ├── ftp-traffic-analysis.png
│   ├── modbus-traffic-analysis.png
│   ├── udp-llmnr-analysis.png
│   └── defensive-script-execution.png
│
└── reports/
    └── investigation-summary.pdf
```

*Only include files and screenshots that you have actually prepared. Do not upload confidential evidence or unredacted network captures.*

## Conclusion

This investigation explored a simulated cyberattack scenario involving a water treatment control environment through network traffic analysis, protocol examination, and defensive incident-response planning.

The findings brought together suspicious network communication, potential IT/OT security concerns, unusual traffic patterns, and manipulated media as interconnected elements of the case scenario.

The project also demonstrated the value of combining packet-level investigation with defensive scripting, threat modelling, evidence preservation, and incident-response recommendations when assessing complex cybersecurity incidents.

---

**Disclaimer:** This repository documents an investigation of a simulated cybersecurity case scenario. It does not represent a confirmed cyberattack against Thames Water or establish the identity of any real-world threat actor.
