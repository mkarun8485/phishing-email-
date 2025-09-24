# Phishing Email Analysis — Report

## Sample Email (Safe Placeholder)
```
From: notifications@secure-bank.example
To: victim@example.com
Subject: Urgent: Account Access Suspended — Verify Now

Dear Customer,

We detected suspicious activity on your SecureBank account and have temporarily suspended access for your protection. To restore access, please verify your identity immediately. Failure to do so within 24 hours will result in permanent suspension.

Verify your account here: hxxps://securebank-login[.]example/verify

Sincerely,
SecureBank Security Team
```

---

## Findings Summary
- **Sender spoofed**: `notifications@secure-bank.example`
- **SPF/DKIM/DMARC**: failed
- **Suspicious link**: mismatched domain
- **Urgent language**: account suspension threat
- **Grammar issues**: minor, but noticeable
- **Classification**: PHISHING (High)
