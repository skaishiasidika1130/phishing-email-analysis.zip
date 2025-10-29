# phishing-email-analysis.zip
To identify common phishing indicators from a suspicious email sample using open-source tools and manual analysis.
phishing-email-analysis
This project was created as part of my cybersecurity internship to demonstrate the process of detecting and reporting phishing emails.

🛡️ Phishing Email Analysis Report
Intern Name: Shaik Aishia Sidika<img width="1044" height="599" alt="Screenshot 2025-10-29 081914" src="https://github.com/user-attachments/assets/3542d7e4-2a52-478a-b1a9-0d488e09eef9" />
<img width="1046" height="595" alt="Screenshot 2025-10-29 081905" src="https://github.com/user-attachments/assets/ab332cff-3ac3-4ce6-8a2a-c0838fef6272" />
<img width="1043" height="593" alt="Screenshot 2025-10-29 081854" src="https://github.com/user-attachments/assets/339179e0-14ac-4753-8b89-bd37fa7fb6a0" />
<img width="1042" height="586" alt="Screenshot 2025-10-29 081843" src="https://github.com/user-attachments/assets/88fe6b42-22d0-4bd0-a369-d2864bb45d70" />
<img width="1044" height="587" alt="Screenshot 2025-10-29 081832" src="https://github.com/user-attachments/assets/b4d5079a-ce49-4625-aadb-651fc4afa903" />
<img width="1039" height="588" alt="Screenshot 2025-10-29 081816" src="https://github.com/user-attachments/assets/7ef20b33-bd2e-4f5b-9fda-ec67e381c4fb" />

Internship Title: Cybersecurity Internship
Objective: Identify phishing characteristics in a suspicious email sample.

Objective
To identify common phishing indicators from a suspicious email sample using open-source tools and manual analysis.

Tools Used
Email client (Gmail) or saved email file (.eml/.txt)
MxToolbox Email Header Analyzer
https://lookup.icann.org/en
https://www.redirect-checker.org/
Web browser (for checking URLs and verifying domains)
Sample Phishing Email
Subject: URGENT: Your Account Has Been Suspended – Verify Now!
Claimed Sender: PayPal Support (support@paypaI.com)

Description:
The email claimed the recipient’s PayPal account would be suspended unless they verified their account within 24 hours.

🕵️‍♂️ Analysis Steps
1. Sender Email Address
Displayed: support@paypaI.com
Actual Domain: paypaI.com (uses uppercase “I” instead of lowercase “l”)
✅ Indicator: Spoofed email domain.
2. Email Header Analysis
SPF/DKIM checks: Failed
Return-Path: info@secure-update-check.com
Origin IP: Unrelated to PayPal mail servers
✅ Indicator: Header inconsistencies show the message wasn’t from PayPal.
3. Suspicious Links or Attachments
“Verify Account” button linked to
http://paypal-verification-securelogin.com
Attached file: Account_Verification_Form.zip
✅ Indicator: Malicious link and attachment detected.
4. Urgent or Threatening Language
“Your account will be permanently suspended within 24 hours if you don’t verify now!”

✅ Indicator: Urgency and fear tactics to force user action.

5. Mismatched URLs
Visible link: www.paypal.com
Hover link: paypal-verification-securelogin.com
✅ Indicator: Mismatched URL redirection.
6. Spelling and Grammar Errors
“We regreat to infrom you about your acccount suspenion.”
✅ Indicator: Poor grammar and spelling errors.

Summary of Phishing Indicators
Indicator	Description
Spoofed Sender	Fake “PayPal” address using similar characters
Header Failures	SPF/DKIM mismatch, fake return path
Fake Link	Directs to non-official domain
Urgent Tone	Threat of suspension
Suspicious Attachment	ZIP file with fake verification form
Grammar Errors	Multiple typos
Mismatched URLs	Link text and destination differ
Conclusion
The analyzed email clearly demonstrates multiple phishing traits including spoofed domains, header mismatches, urgency-based language, and fake URLs.
Recommendation: Do not click any links or download attachments. Report the email as phishing.Uploading Screenshot 2025-10-21 181912.png… Screenshot 2025-10-21 183311 Screenshot 2025-10-21 183328 Screenshot 2025-10-21 183341 Screenshot 2025-10-21 183353 Screenshot 2025-10-21 183406 Screenshot 2025-10-21 183428 phishing-email-analysis.zip
