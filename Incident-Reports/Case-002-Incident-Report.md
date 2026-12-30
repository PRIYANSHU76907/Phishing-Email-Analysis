# CASE 002 - SUSPICIOUS RECRUITMENT EMAIL INVESTIGATION

## 1. Incident Overview

Incident ID: PHISH-002
Investigation Date: 30 December 2026
Incident Type: Potential Recruitment Phishing
Severity: Medium (Analyst Assessment)
Classification: Suspicious - Phishing Not Confirmed
Status: Investigation Completed with Limitations

## 2. Incident Description

An email claiming that the recipient had been shortlisted
for an IBM internship program was investigated for
potential phishing and social engineering indicators.

The email originated from edufyitech.in and contained
a shortened Google Forms URL. The claimed association
with IBM could not be independently verified.

## 3. Evidence Collection

Original File: Sample-02-Suspicious.eml
File Size: 19315 bytes
Evidence Integrity: SHA-256 hash generated
Extracted Email Headers: 11
Extracted URLs: 1

The original email was preserved for forensic analysis.

## 4. Email Header Analysis

Sender Domain: edufyitech.in
Sending IP: 209.85.220.41
SPF: Pass
DMARC: Pass
Recipient Field: Undisclosed Recipients

Successful authentication does not establish the
legitimacy of the recruitment opportunity.

## 5. IP Infrastructure Analysis

IP Address: 209.85.220.41
Organization: Google LLC
Hostname: mail-sor-f41.google.com
ASN: AS15169
Network: 209.85.128.0/17

Reverse DNS and ARIN RDAP results were consistent
with Google mail infrastructure.

## 6. VirusTotal IP Reputation

Malicious: 0
Suspicious: 0
Harmless: 58
Undetected: 34
Community Reputation: -36

## 7. AbuseIPDB Investigation

Abuse Confidence Score: 0%
Total Reports: 186
Distinct Reporting Users: 30
Whitelisted: True
Reporting Window: 90 Days

The IP belongs to shared mail infrastructure.
Historical reports do not establish that this
particular email is malicious.

## 8. Domain Reputation Analysis

Sender Domain: edufyitech.in

Malicious: 1
Suspicious: 1
Harmless: 57
Undetected: 33
Community Reputation: -1

Flagging Vendors:
CRDF - Malicious
Gridinsoft - Suspicious

URL Domain: forms.gle

Malicious: 1
Suspicious: 0
Harmless: 58
Undetected: 33
Community Reputation: -5

Flagging Vendor:
Bkav - Malicious

## 9. URL Analysis

Protocol: HTTPS
Hostname: forms.gle
Port: 443
URL Type: Shortened Google Forms Link
Form Identifier: Redacted

The URL was analyzed without visiting the destination.
The final destination and form contents remain unverified.

## 10. Potential Social Engineering Indicators

- Unverified association with IBM.
- Recruitment-based congratulatory message.
- Third-party sender domain.
- Undisclosed recipients.
- Shortened external form link.
- Limited negative domain reputation signals.

## 11. MITRE ATT&CK Mapping

T1566 - Phishing
T1566.002 - Spearphishing Link

Mapping is provisional and represents a potential
attack technique, not confirmed malicious activity.

## 12. Recommended Mitigation

- Avoid interacting with the unverified form.
- Do not disclose personal or financial information.
- Verify the opportunity through official IBM channels.
- Report the email to the security team if applicable.
- Preserve original evidence for further investigation.
- Avoid blocking shared Google infrastructure solely
  on the basis of this investigation.

## 13. Tools and Technologies

- Windows PowerShell
- VirusTotal API v3
- AbuseIPDB API v2
- ARIN RDAP API
- NSLookup
- Resolve-DnsName
- SHA-256 Hashing
- Regular Expressions
- OSINT and Threat Intelligence

## 14. Investigation Limitations

The actual form contents and recruitment affiliation
were not independently verified.

Basic URL extraction may miss links in other
MIME-encoded email sections.

Limited vendor detections may represent false positives.
No endpoint compromise or credential theft was established.

## 15. Final Verdict

The email is classified as suspicious with an
analyst-assigned Medium severity.

Further verification is recommended before interaction.
Available evidence is insufficient to confirm phishing.

