# Arya Rakshit

**Blue Team Trainee | Threat Detection, Phishing Analysis & Security Automation**

Barasat, India · [LinkedIn](https://www.linkedin.com/in/aryarakshit) · [aryarakshit@outlook.in](mailto:aryarakshit@outlook.in)

## Summary

B.Tech IT student at Guru Nanak Institute of Technology (GNIT), Kolkata, focused on defensive security. I build detection and triage tools in Python, test them, and write down what they can and can't do. Working towards cloud security. Open to blue team internships and entry-level roles.

## Skills

| Area | Tools and topics |
|---|---|
| **Detection and SIEM** | Wazuh, Splunk, Sysmon, Microsoft Sentinel, MITRE ATT&CK mapping |
| **Investigation** | Wireshark, Volatility, phishing analysis, alert triage |
| **Programming** | Python, JavaScript / Node.js, TypeScript, SQL |
| **Tooling** | Git, Docker, SQLite, pytest, GitHub Actions |

## Security projects

**[Indian Bank Phishing Domain Monitor](https://github.com/aryarakshit/Indian-Bank-Phishing-Domain-Monitor)** · Python, asyncio, SQLite, Docker
- Watches Certificate Transparency logs for domains imitating Indian banks and UPI brands, and scores each one from 0 to 100.
- Catches look-alike characters and typo domains, then sends alerts to Telegram or Discord.

**[SOC AI Triage Audit](https://github.com/aryarakshit/SOC-AI-Triage-Audit)** · Python, Ollama, Pydantic
- Measured a local 7B model on 100 synthetic Wazuh and Sysmon alerts: 64% agreement with the correct verdicts and 9 missed attacks.
- Built a human-review gate that held back all 9 missed attacks before they could be auto-closed.

**[DNS Threat Detector](https://github.com/aryarakshit/DNS-Threat-Detector-Home-Network)** · Python, scikit-learn
- Finds algorithm-generated malware domains in Pi-hole and Zeek logs, using 14 text features and a query-burst check.
- Benchmarked on synthetic data only. Testing on real traffic is the next step.

**[Wazuh Alert Fatigue Reduction](https://github.com/aryarakshit/Wazuh-Alert-Fatigue-Reduction)** · Python, Wazuh rules
- Method for writing narrow suppression rules, then replaying ATT&CK-style events to check that no attack is hidden.
- Validated in simulation, not on a live Wazuh server.

**[Ransomware Tripwire](https://github.com/aryarakshit/Ransomware-Tripwire-Host-Isolation)** · Python, PowerShell, Wazuh
- Decoy files that ransomware should touch first, with Wazuh rules and scripts that isolate the host.
- Validated in simulation, not against real ransomware.

**[SOC Honeypot Pipeline](https://github.com/aryarakshit/SOC-Honeypot-Pipeline)** · Python, Cowrie, SQLite · *team of four*
- Maps SSH and Telnet attacker commands to MITRE ATT&CK with 35 rules, scores the risk and writes triage reports.

## Other projects

- **[Vigiles](https://github.com/aryarakshit/Vigiles)** · Rust, Solidity: on-chain vault that puts hard limits on AI trading agents. Live on a test network.
- **[Probus](https://github.com/aryarakshit/Probus)** · Python, Rust: Bittensor hackathon entry that rewards breaking AI-written Rust translations.
- **[Recur](https://github.com/aryarakshit/Recur)** · Python, FAISS: Discord support bot that answers from official documents, built for the RECURSIVE 2026 hackathon.
- **[FairTerms](https://github.com/aryarakshit/FairTerms)** · Flutter, Node.js, FastAPI: finds bias in payment terms offered to small businesses. Built for the GDG Solution Challenge 2026.

## Certifications

- TryHackMe Security Analyst Level 1 (SAL1)
- TryHackMe SOC Level 1
- TryHackMe Defending Azure, December 2026

## Education

**B.Tech in Information Technology**, Guru Nanak Institute of Technology, Kolkata
