# CASE 001 - LEGITIMATE EMAIL INVESTIGATION

## 1. Incident Overview

Case ID: PHISH-001
Analyst: Priyanshu Rana
Investigation Date: 26-30 December 2026
Incident Type: Email Security Investigation
Severity: Low (Provisional)
Classification: Likely Legitimate

## 2. Investigation Objective

Investigate an email received from Internshala to
identify potential phishing indicators and establish
a baseline for comparison with suspicious emails.

## 3. Evidence Collection

Original File: Sample-01-Legitimate.eml
File Size: 40990 bytes
Evidence Integrity: SHA-256 hash generated

The original email was preserved for analysis.

## 4. Email Header Analysis

Sender Domain: internshala.com
Sending IP: 76.223.181.83
Email Service: Amazon SES
Receiving Server: mx.google.com
SPF: PASS
DKIM: PASS
DMARC: PASS
DMARC Policy: REJECT
Transport Encryption: TLS 1.3

All three email authentication checks passed
according to the recorded header analysis.

## 5. VirusTotal Investigation

Investigated IP: 76.223.181.83
Detection Ratio: 0/92
Malicious Detections: 0
Network Owner: Amazon.com, Inc.
ASN: AS16509
Network Range: 76.223.176.0/21

No malicious IP reputation indicators were
identified in the recorded VirusTotal report.

## 6. AbuseIPDB Investigation

Abuse Confidence Score: 0%
Historical Abuse Reports: 1
Reports in Last 60 Days: 0
ISP: Amazon Web Services
ASN: AS16509
Hostname: c181-83.smtp-out.ap-south-1.amazonses.com

The investigated IP is associated with Amazon
mail infrastructure.

## 7. URL Investigation

Extracted URLs were preserved separately.
Domain extraction was performed without
visiting the extracted links.

Full destination legitimacy remains unverified.

## 8. Threat Intelligence Correlation

VirusTotal and AbuseIPDB findings indicate
low IP reputation risk at the time of analysis.

Email authentication results and infrastructure
ownership are consistent with legitimate delivery.

## 9. Risk Assessment

Risk Level: Low (Provisional)
Phishing Confirmed: No
Malicious IP Indicators: None identified
Containment: Not justified by available evidence

## 10. Recommended Actions

- Verify unexpected requests through official channels.
- Avoid sharing sensitive information with unknown parties.
- Preserve investigation evidence.
- Avoid blocking legitimate shared mail infrastructure.

## 11. Tools and Technologies

- Windows PowerShell
- VirusTotal
- AbuseIPDB
- CyberChef
- Email Header Analysis
- SHA-256 Hashing
- OSINT
- Threat Intelligence

## 12. Investigation Limitations

Successful email authentication does not guarantee
that email content is safe.

A zero malicious detection ratio does not establish
the safety of all links or attachments.

The latest hostname and hash outputs have not been
independently reviewed. Attachment safety and final
URL destinations remain unverified.

## 13. Final Assessment

Based on the available authentication and IP
reputation evidence, the email is classified as
likely legitimate with provisional Low severity.

This case provides a baseline for comparison
with Case 002, a suspicious recruitment email.

