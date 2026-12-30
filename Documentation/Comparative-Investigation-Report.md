# COMPARATIVE PHISHING EMAIL INVESTIGATION

Analyst: Priyanshu Rana
Investigation Period: 26-30 December 2026
Total Email Samples: 2

## 1. Objective

Compare two email samples using email authentication,
header analysis, IP reputation, URL investigation
and threat intelligence to identify potential phishing.

## 2. Comparative Findings

| Parameter | Case 001 | Case 002 |
|---|---|---|
| Case ID | PHISH-001 | PHISH-002 |
| Sender Domain | internshala.com | edufyitech.in |
| Sending IP | 76.223.181.83 | 209.85.220.41 |
| Infrastructure | Amazon SES | Google |
| SPF | Pass | Pass |
| DKIM | Pass | Not verified |
| DMARC | Pass | Pass |
| VirusTotal IP Detections | 0/92 | 0/92 |
| AbuseIPDB Score | 0% | 0% |
| Sender Domain Malicious Detections | Not recorded | 1/92 |
| Sender Domain Suspicious Detections | Not recorded | 1/92 |
| Risk Level | Low | Medium |
| Classification | Likely Legitimate | Suspicious |

## 3. Case 001 Assessment

Email authentication checks passed successfully.
IP reputation findings were consistent with
legitimate Amazon mail infrastructure.

No significant malicious IP reputation indicators
were identified.

Verdict: Likely legitimate, subject to limitations.

## 4. Case 002 Assessment

The email claimed an association with an IBM
internship program and contained a shortened
Google Forms link.

The claimed affiliation remains unverified.
Limited negative domain reputation signals
and potential social engineering indicators
were identified.

Verdict: Suspicious recruitment email.
Phishing is not conclusively established.

## 5. Investigation Methodology

- Original email evidence preservation
- SHA-256 file hashing
- Email header extraction
- SPF, DKIM and DMARC analysis
- IP reputation investigation
- VirusTotal and AbuseIPDB correlation
- REST API integration using PowerShell
- URL extraction and decoding
- DNS and domain reputation analysis
- Security vendor detection analysis
- Risk classification and incident reporting

## 6. Key Security Lessons

- Passing email authentication does not guarantee safety.
- Legitimate cloud infrastructure can be abused.
- HTTPS does not establish website legitimacy.
- Individual vendor detections may be false positives.
- Multiple evidence sources should be correlated.
- Suspicious indicators are not necessarily confirmed IOCs.

## 7. Recommended Mitigation

- Verify recruitment offers through official channels.
- Avoid interacting with unverified links.
- Never disclose sensitive information to unknown parties.
- Report suspicious emails to security teams.
- Preserve original evidence for investigation.
- Avoid unnecessary blocking of shared infrastructure.

## 8. Investigation Limitations

Final URL destinations and attachment safety
were not fully verified.

The specific Google Form was not visited.
No credential theft or endpoint compromise
was established.

Risk classifications are analyst assessments
based on available evidence.

## 9. Conclusion

This project demonstrates a practical SOC-style
email investigation workflow involving evidence
collection, threat intelligence correlation,
risk assessment and incident documentation.

The comparative investigation highlights the
importance of evidence-based decision-making
when distinguishing legitimate and suspicious emails.

