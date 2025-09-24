# 🔒 Task 2: Phishing Email Analysis Report

**Cyber Security Internship | Elevate Labs**  

**Prepared by:** Glen Dsouza  
**Date:** 24th September 2025  

---

## 📧 1. Introduction

This report presents an analysis of a **suspicious email** received to identify characteristics of a **phishing attack**.  
The aim is to understand tactics used by attackers and provide recommendations to prevent falling victim to such attacks.

---

## 🕵️‍♂️ 2. Methodology

To analyze the email, the following steps were performed:

1. **Obtain a sample phishing email**  
   - Used a publicly available phishing sample email resembling a real Amazon notification.

2. **Examine sender's email address**  
   - Checked for spoofing or unusual domain.

3. **Analyze email headers**  
   - Used an online header analyzer to verify SPF, DKIM, and DMARC results.

4. **Inspect links and attachments**  
   - Hovered over URLs to identify mismatched destinations.
   - Checked attachments for suspicious file types.

5. **Review email content**  
   - Looked for urgent or threatening language.
   - Checked for grammar and spelling errors.
   - Noted generic greetings.

6. **Document phishing traits**  
   - Summarized findings in a structured table and bullet points.

---

## 🔗 3. Email Overview

| Attribute           | Details                          |
|--------------------|---------------------------------|
| **Sender**          | Amazon Customer Service <support@amazon.com> |
| **Recipient**       |(not specified in sample).           |
| **Subject**         | Your Amazon Order Has Been Cancelled |
| **Date Received**   | 24th September 2025              |
| **Attachments**     | None                             |
| **Links**           | http://amazon-verify-account.com |

---

## ⚠️ 4. Indicators of Phishing

- **Suspicious Sender Email:** Appears legitimate but could be spoofed.  
- **Urgent/Threatening Language:** Mentions "suspicious activity" and "permanent suspension."  
- **Generic Greeting:** Starts with "Dear Customer" instead of personalized name.  
- **Suspicious Link:** Link directs to a non-Amazon domain.  
- **No Personalization:** Lacks account-specific information.  
- **Grammar & Spelling:** Minor errors present, consistent with phishing emails.  

---

## 🛠 5. Technical Analysis

```text
Email Header Analysis:

Received: from unknown[203.0.113.45] by mail.domain.com
SPF: fail
DKIM: fail
DMARC: fail
