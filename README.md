# Phishing Email Analyzer
A browser-based tool that scores emails for phishing risk (0-100, Low to Critical), using rule-based checks on the sender, message wording, links and attachments, with the evidence shown for every flag.

Link here: https://emailphishinganalyzer.netlify.app/

<img width="2560" height="1422" alt="overview" src="https://github.com/user-attachments/assets/e3b59e78-600f-46b7-bc25-55fd0ce65532" />

<img width="2560" height="1418" alt="sampletest" src="https://github.com/user-attachments/assets/6e019796-8989-4e73-b55e-f8b92d8b2bc0" />

## Why this project?
Emails are one of the modes of communication in corporate and digital world. By determining legitimate and phished emails, this will help the company, employees, and other people reduce the impact of cyber attacks. I want a simple tool that can give idea to people on what they should watch out in an email before transacting or clicking links.

## Features
<li> Manual Entry - type of paste the sender name, sender email address, subject, email content, links (one per line), attachment file names </li>
<li>.eml Upload - upload a .eml file and the form fills in automatically. 

To get the .eml file of an email:
1. Click on the 3 dots beside the reply button
2. Simply click the  "Download message"
<img width="502" height="896" alt="downloadmessage" src="https://github.com/user-attachments/assets/0e2472a7-b7f9-47f9-b0ed-eb12c2a776b3" />
</li>
<li>Header analysis (.eml only): reads SPF, DKIM and DMARC results, and compares Reply-To and Return-Path to the sender's domain.</li>
<li>Link-text mismatch detection: catches links that display one address but go somewhere else.</li>
<li>Explainable results: each flag shows its points and the exact evidence that triggered it.</li>
<li>Private by design: everything runs in your browser. No email data is uploaded or stored.</li>

## How the scoring works

Each warning sign adds points. The total is capped at 100.
 
| Category | Examples (points) |
|---|---|
| **Sender** | Domain imitates a known brand (30), display name claims a brand but the domain doesn't match (25), official-sounding sender using a free email (20), high-risk domain ending (10) |
| **Message** | Asks for passwords or personal details (20), money or gift card requests (18), prize bait (15), account threats (12), urgency (10), generic greeting (8) |
| **Links** | Imitates a brand (30), raw IP address (25), link text differs from destination (25), `@` trick (20), shortened link (12), high-risk ending (10), no HTTPS (8) |
| **Headers** (`.eml`) | DMARC fail (20), SPF fail (15), DKIM fail (15), Reply-To on a different domain (15), SPF softfail (8), Return-Path differs (5) |
| **Attachments** | Program or script file (30), double extension like `invoice.pdf.exe` (25), macro-enabled document (20), compressed file (15) |

**Combined signals:** if the sender looks fake or the email asks for sensitive information, *and* a link looks suspicious, the score is raised to at least 60. Risky signals together are stronger evidence than any single one.
 
| Score | Level | Meaning |
|---|---|---|
| 0-24 | Low | Few warning signs, but stay careful |
| 25-49 | Medium | Suspicious, verify through an official channel |
| 50-74 | High | Likely phishing |
| 75-100 | Critical | Almost certainly phishing |

## Try it with sample emails
You can download the .eml files on files folder to see how the program scores each emails.

## Run it locally
 
No install or build step is needed.
 
1. Download or clone this repository.
2. Open `index.html` in any modern browser.
