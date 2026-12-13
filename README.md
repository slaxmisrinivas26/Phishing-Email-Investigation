# Phishing Email Analysis – sample-10.eml

Project Overview

This project focuses on analysing a suspicious email to identify possible phishing indicators. The investigation was carried out using email header inspection, URL analysis, and online security analysis tools.

The sample email promotes an OKX Web3 Extension and encourages the recipient to install the browser extension and create or import a cryptocurrency wallet.

Objective

- Examine the sender and email headers.
- Check SPF, DKIM, and DMARC authentication results.
- Identify suspicious URLs and inconsistencies.
- Check for attachments and other potentially harmful content.
- Use security analysis tools to assess the email.

Tools Used

- Thunderbird – Email inspection
- Sublime Text – Raw email and source-code inspection
- VirusTotal – URL and file reputation checks
- Hybrid Analysis – Security analysis
- PhishTool – Phishing investigation
- URLScan.io – URL analysis
- URL unshortening tools – URL inspection
- Cisco Talos Intelligence – Threat intelligence lookup

Key Findings

- The sender address and displayed organisation name do not clearly match.
- SPF authentication returned NONE.
- DKIM authentication returned FAIL.
- DMARC authentication returned NONE.
- The email contains a Chrome Web Store link with suspicious URL characteristics.
- Two different extension identifiers were found during inspection.
- No separate file attachment was identified.
- The security scans did not confirm malware in the sample.

Final Assessment

Classification: SUSPICIOUS – POTENTIAL PHISHING

The investigation identified multiple suspicious indicators, particularly the failed email authentication and inconsistent extension identifiers.

However, the available scan results did not confirm malware. Therefore, the email cannot be declared safe based only on those results.

The email should be treated as suspicious, and the extension link should not be trusted without independent verification.

Skills Practised

- Email header analysis
- SPF, DKIM, and DMARC interpretation
- URL investigation
- Phishing indicator identification
- Security tool usage
- Basic threat assessment
- SOC L1 investigation and documentation

Project Files

- "sample-10.eml" – Original email sample
- "Phishing_Email_Analysis_Report.pdf" – Detailed investigation report

Disclaimer

This project was conducted for educational and cybersecurity learning purposes. The sample was analysed without intentionally interacting with or installing the promoted browser extension.
