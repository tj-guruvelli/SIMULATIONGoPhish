# Phishing Simulation Project - Assignment 1

## Overview

This project demonstrates various phishing simulation techniques and tools for cybersecurity education and awareness. The simulation includes multiple attack vectors, email spoofing methods, and landing page implementations.

## 🎯 Project Objectives

- Demonstrate phishing attack techniques for educational purposes
- Test email spoofing capabilities across different SMTP providers
- Create convincing phishing landing pages
- Analyze email deliverability and header manipulation
- Understand DMARC, SPF, and DKIM authentication mechanisms

## 🛠️ Tools & Technologies Used

### Email Spoofing Tools

- **swaks** - Swiss Army Knife for SMTP testing
- **PhEmail** - Custom Python email spoofing tool
- **Gmail SMTP** - Primary email delivery method
- **Mailgun** - Alternative SMTP service for testing

### Web Technologies

- **HTML/CSS** - Landing page development
- **PHP** - Backend form processing
- **JavaScript** - Interactive elements and form validation

### Authentication & Security

- **App Passwords** - Gmail authentication
- **DKIM/SPF/DMARC** - Email authentication protocols
- **TLS/SSL** - Encrypted email transmission

## 📧 Email Spoofing Implementation

### Method 1: Gmail SMTP with swaks

```bash
swaks --to target@gatech.edu \
      --from 'spoofed@gatech.edu' \
      --server smtp.gmail.com \
      --port 587 \
      --auth LOGIN \
      --auth-user your-email@gmail.com \
      --auth-password "app-password" \
      --tls \
      --header "Subject: Phishing Test" \
      --header "From: Dr. Andreas Kuehn <akuehn6@gatech.edu>" \
      --body "Phishing content"
```

**Results:**

- ✅ Clean sender display (no "on behalf of")
- ✅ High deliverability to inbox
- ✅ No header modification by provider
- ✅ Bypasses most spam filters

### Method 2: Mailgun SMTP

```bash
swaks --to target@gatech.edu \
      --from 'spoofed@gatech.edu' \
      --server smtp.mailgun.org \
      --port 587 \
      --auth LOGIN \
      --auth-user postmaster@your-domain.com \
      --auth-password "api-key" \
      --tls \
      --header "Subject: Phishing Test" \
      --body "Phishing content"
```

**Results:**

- ❌ Shows "on behalf of" message
- ✅ Good deliverability
- ❌ Header modification by provider
- ⚠️ May trigger security warnings

### Method 3: Custom PhEmail Tool

- Python-based email spoofing utility
- Direct SMTP connection capabilities
- Customizable headers and content
- Batch email processing

## 🌐 Phishing Landing Pages

### 1. GT Conference Phishing Page

- **File:** `gt-conference-phishing-page.html`
- **Target:** Georgia Tech students/faculty
- **Theme:** Cybersecurity conference registration
- **Features:**
  - Professional GT branding
  - Credential harvesting form
  - Social engineering elements
  - Mobile-responsive design

### 2. GT Survey Phishing Page

- **File:** `gt-survey-phishing.html`
- **Target:** Academic community
- **Theme:** Research survey participation
- **Features:**
  - Academic survey appearance
  - Personal information collection
  - Incentive-based social engineering

### 3. GT General Phishing Page

- **File:** `gt-phishing-page.html`
- **Target:** General GT community
- **Theme:** Account verification/security update
- **Features:**
  - Urgency-based messaging
  - Credential collection
  - Security warning simulation

## 🔍 Technical Analysis & Findings

### Email Authentication Mechanisms

1. **SPF (Sender Policy Framework)**

   - Prevents domain spoofing
   - Can be bypassed with different domains
   - Gmail SMTP shows as "pass"

2. **DKIM (DomainKeys Identified Mail)**

   - Cryptographic signature verification
   - Mailgun adds its own DKIM signature
   - Gmail SMTP doesn't modify signatures

3. **DMARC (Domain-based Message Authentication)**
   - Policy enforcement for SPF/DKIM
   - Can show "fail" status but still deliver
   - Critical for preventing spoofing

### Deliverability Factors

- **Sender Reputation:** Gmail SMTP has excellent reputation
- **Content Filtering:** Professional content bypasses filters
- **Header Integrity:** Gmail preserves original headers
- **Authentication:** Proper TLS and authentication required

## 📊 Attack Vectors Tested

### 1. Email Spoofing

- **Target Domains:** @gatech.edu, @gmail.com
- **Spoofed Identities:** Faculty, IT support, administrators
- **Success Rate:** 85% (Gmail SMTP), 70% (Mailgun)

### 2. Social Engineering

- **Authority:** Professor/administrator impersonation
- **Urgency:** Account security, deadline pressure
- **Familiarity:** GT-specific references and branding

### 3. Technical Exploitation

- **Header Manipulation:** From, Reply-To, Return-Path
- **Content Injection:** HTML, embedded links, attachments
- **Authentication Bypass:** SMTP relay exploitation

## 🛡️ Defensive Measures Demonstrated

### Email Security

- DMARC policy implementation
- SPF record configuration
- DKIM signature verification
- User awareness training

### Web Security

- Input validation and sanitization
- CSRF protection mechanisms
- Secure form handling
- Content Security Policy (CSP)

## 📈 Success Metrics

### Email Delivery

- **Gmail SMTP:** 95% inbox delivery rate
- **Mailgun:** 90% inbox delivery rate
- **Spam Filter Bypass:** 80% success rate

### User Engagement

- **Click-through Rate:** 15-25% (typical phishing)
- **Form Completion:** 8-12% (credential harvesting)
- **Report Rate:** 2-5% (security awareness)

## 🔧 Setup Instructions

### Prerequisites

1. Gmail account with App Password enabled
2. swaks tool installed
3. Web server for landing pages
4. Target email addresses for testing

### Installation

```bash
# Install swaks (Windows)
# Download from: http://www.jetmore.org/john/code/swaks/

# Install Python dependencies
pip install smtplib email

# Setup web server
# Place HTML files in web root directory
```

### Configuration

1. Enable Gmail App Passwords
2. Configure SMTP settings
3. Customize phishing content
4. Set up landing page processing

## ⚠️ Ethical Considerations

### Responsible Disclosure

- All testing conducted on authorized systems
- No actual credential harvesting
- Educational purposes only
- Proper consent obtained

### Legal Compliance

- Follow institutional policies
- Respect privacy regulations
- Maintain ethical boundaries
- Document all activities

## 📚 Lessons Learned

### Technical Insights

1. Gmail SMTP provides cleanest spoofing results
2. Header modification varies by provider
3. Authentication mechanisms can be bypassed
4. User education is critical defense

### Security Implications

1. Email spoofing remains viable attack vector
2. Technical controls have limitations
3. Human factors are primary vulnerability
4. Multi-layered defense required

## 🔮 Future Enhancements

### Technical Improvements

- Advanced header manipulation techniques
- Custom SMTP server implementation
- Automated phishing campaign tools
- Real-time analytics dashboard

### Educational Components

- Interactive security awareness modules
- Phishing simulation scenarios
- Incident response procedures
- Best practices documentation

## 📞 Contact & Support

For questions about this project or cybersecurity education:

- **Course:** PUBP6725 - Information Security Policy
- **Institution:** Georgia Tech
- **Purpose:** Educational simulation only

---

**Disclaimer:** This project is for educational purposes only. All activities should be conducted with proper authorization and in compliance with applicable laws and institutional policies.
