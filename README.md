# Phishing Email Analysis & Threat Investigation

## Project Overview

A practical SOC-style cybersecurity project focused on phishing email analysis, threat intelligence, security automation, risk assessment and incident reporting.

## Project Objectives

- Investigate legitimate and suspicious emails.
- Identify potential phishing indicators.
- Analyze email authentication mechanisms.
- Automate threat intelligence collection.
- Prepare professional incident investigation reports.

## Tools and Technologies

- Windows PowerShell
- VirusTotal API v3
- AbuseIPDB API v2
- CyberChef
- ARIN RDAP
- DNS Lookup
- SHA-256 Hashing
- Regular Expressions
- MITRE ATT&CK
- Git and GitHub

## Investigation Workflow

1. Email evidence collection
2. SHA-256 hash generation
3. Email header extraction
4. SPF, DKIM and DMARC analysis
5. IP reputation investigation
6. Threat intelligence correlation
7. URL extraction and decoding
8. DNS and domain reputation analysis
9. Risk classification
10. Incident reporting

## Investigation Results

| Parameter | Case 001 | Case 002 |
|---|---|---|
| Sender Domain | internshala.com | edufyitech.in |
| SPF | Pass | Pass |
| DKIM | Pass | Not Verified |
| DMARC | Pass | Pass |
| VirusTotal IP Detection | 0/92 | 0/92 |
| AbuseIPDB Score | 0% | 0% |
| Risk Level | Low | Medium |
| Classification | Likely Legitimate | Suspicious |

## Project Highlights

- Investigated two real-world email samples.
- Integrated two threat intelligence REST APIs.
- Automated email header and URL extraction.
- Documented six investigated security indicators.
- Prepared two incident investigation reports.
- Created a comparative investigation report.
- Performed individual security vendor analysis.

## MITRE ATT&CK Mapping

- T1566: Phishing
- T1566.002: Spearphishing Link

This mapping represents a potential attack technique rather than a confirmed attack.

## Project Deliverables

- [Case 001 Report](Incident-Reports/Case-001-Incident-Report.md)
- [Case 002 Report](Incident-Reports/Case-002-Incident-Report.md)
- [Combined IOC Summary](IOC-Analysis/Combined-IOC-Summary.csv)
- [Comparative Report](Documentation/Comparative-Investigation-Report.md)

## Skills Demonstrated

- Phishing Email Analysis
- Email Forensics Fundamentals
- Threat Intelligence
- IOC Analysis
- PowerShell Scripting
- REST API Integration
- Security Automation
- DNS Investigation
- Risk Assessment
- Incident Investigation
- Technical Documentation

## Investigation Limitations

Clean IP reputation and successful email authentication do not guarantee email safety.

Final URL destinations and attachment safety were not fully verified.

Case 002 was classified as suspicious, but phishing was not conclusively confirmed.

No credential theft or endpoint compromise was established.

## Privacy and Ethics

This project was conducted for educational and defensive cybersecurity purposes.

Private emails, personal identifiers, tracking URLs and API credentials must be excluded from public publication.

## Future Enhancements

- Reusable PowerShell investigation scripts
- Advanced email decoding
- Automated risk scoring
- SIEM integration
- Automated incident report generation

## Author

Priyanshu Rana

Cybersecurity and SOC Analyst Portfolio

LinkedIn: https://www.linkedin.com/in/priyanshu-rana-a30404267

GitHub: https://github.com/PRIYANSHU76907

