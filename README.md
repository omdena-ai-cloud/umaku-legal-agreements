# Umaku Legal Agreements

Official legal documentation for the Umaku platform by Omdena Inc. This repository maintains versioned copies of all legal agreements, terms, and policies for transparency and compliance purposes.

## 📋 Overview

This repository serves as the authoritative source for all legal agreements related to the Umaku platform. All documents are version-controlled to provide:

- **Transparency** - Public access to all terms and policies
- **Immutability** - Historical versions are preserved and cannot be altered
- **Compliance** - Audit trail for legal and regulatory requirements
- **Traceability** - Each user consent is linked to a specific document version

## 📚 Documents

### Terms and Conditions

**Current Version:** v1.0
**Effective Date:** **[1/01/2025]**
**Document:** [terms-and-conditions/v1.0.md](terms-and-conditions/v1.0.md)

The Umaku.ai Customer Agreement governs the use of the Umaku platform and services provided by Omdena Inc.

**View on Platform:** [https://umaku.ai/terms-and-conditions](https://umaku.ai/terms-and-conditions)

## 📁 Repository Structure

```
umaku-legal-agreements/
├── README.md                          # This file
└── terms-and-conditions/
    ├── v1.0.md                       # Current version
    ├── CHANGELOG.md                  # Version history
    └── [future versions]
```

## 🔄 Versioning

### Version Numbering

We use semantic versioning for legal documents:

- **Major version (X.0)** - Significant changes that materially alter user rights or obligations
- **Minor version (X.Y)** - Clarifications, additions, or non-material changes

Examples:

- `v1.0` - Initial version
- `v1.1` - Minor clarification or addition
- `v2.0` - Major revision requiring re-acceptance

### Version History

Each document directory contains a `CHANGELOG.md` file documenting:

- What changed between versions
- Effective date of each version
- Reason for the update
- Whether re-acceptance is required

### Immutability Guarantee

**Once published, document versions are never modified.** This ensures:

- Users who accepted v1.0 can always reference what they agreed to
- Legal compliance and audit requirements are met
- Trust and transparency with our user community

If changes are needed, a new version is created instead.

## 🔗 Integration

### Platform Integration

The Umaku platform automatically:

1. Displays the latest version to users during signup
2. Records which version each user accepted
3. Stores a reference to the GitHub URL for that specific version
4. Maintains an immutable audit trail of all consents

### Technical Details

**GitHub URLs (Stored in Database):**

```
https://github.com/omdena-ai-cloud/umaku-legal-agreements/blob/main/terms-and-conditions/v1.0.md
```

**Platform URLs (User-Facing):**

```
https://umaku.ai/terms-and-conditions           # Latest version
https://umaku.ai/terms-and-conditions/v1.0      # Specific version
```

## 📝 Document Format

All legal documents in this repository:

- Are written in Markdown for readability and version control
- Include effective date and version number at the top
- Use clear, structured sections with headings
- Are reviewed by legal counsel before publication

## 🔔 Updates and Notifications

### When We Update Documents

We update legal documents when:

- Legal or regulatory requirements change
- We add new features or services
- We need to clarify existing terms
- User feedback indicates confusion

### How Users Are Notified

When a major version is released:

1. Existing users are notified via email
2. Users may be required to re-accept updated terms
3. The platform displays a notification on next login
4. Changes are documented in the CHANGELOG

Minor updates typically don't require re-acceptance but are still communicated to users.

## 👥 About Omdena Inc.

Omdena Inc. is the company behind the Umaku platform. We are committed to:

- Transparency in our legal agreements
- Protecting user privacy and data
- Complying with all applicable laws and regulations
- Building trust with our community

## 📧 Contact

### Legal Questions

For questions about these legal documents:

- **Email:** support@omdena.com
- **Subject Line:** "Legal Agreement Question - [Document Name]"

### Technical Issues

For technical issues with the platform:

- **Support:** support@umaku.ai

### Report Issues

Found a typo or error in a document? Please:

1. Open an issue in this repository
2. Describe the issue clearly
3. Specify the document and version
4. We'll review and create a new version if needed

## 📜 License

The legal documents in this repository are:

- **Copyright © 2024-2026 Omdena Inc.** All rights reserved.
- Published for transparency and user reference
- Not licensed for reuse or modification by third parties
- Specific to the Umaku platform and services

## 🔐 Compliance

This repository supports compliance with:

- **GDPR** (General Data Protection Regulation)
- **EU AI Act** (Artificial Intelligence Act)
- **CCPA** (California Consumer Privacy Act)
- **SOC 2** (Service Organization Control 2)
- **ISO 27001** (Information Security Management)

### GDPR Compliance Features

Our Terms and Conditions (v1.0) include comprehensive GDPR provisions:

- **Article 28 Compliance:** Data Processing Addendum (DPA) with processor obligations
- **Breach Notification:** 72-hour notification requirement for personal data breaches
- **Sub-processor Transparency:** Disclosure of sub-processors with customer objection rights
- **International Transfers:** Standard Contractual Clauses (SCCs) for EU-US data transfers
- **Data Subject Rights:** Support for access, rectification, erasure, and portability
- **Data Minimization:** Processing limited to what's necessary for service provision

### EU AI Act Compliance

Umaku.ai is classified as **general-purpose and low-risk AI** under EU regulations:

- **Transparency:** Clear disclosure of AI capabilities and limitations
- **Risk Classification:** Not intended for high-risk AI applications (medical, legal, employment decisions)
- **Human Oversight:** Customer responsibility for reviewing AI outputs
- **No Training on Customer Data:** AI models not trained on customer data without explicit consent
- **Output Disclaimers:** Clear warnings about potential inaccuracies or biases in AI outputs

### Data Sovereignty

**Geographic Restrictions (Section 7.3):**

Customer data is processed and stored **only** in approved regions:

- ✅ **Europe** (EU data centers)
- ✅ **United States** (US data centers)
- ✅ **Japan** (Japan data centers)

❌ No data processing or storage outside these regions without customer instruction or legal requirement.

### Customer Data Protection

- **Ownership:** Customer retains full ownership of Customer Data
- **No Training:** Customer Data not used to train AI models without explicit consent
- **Export Rights:** 2-week timeline for data export requests in standard formats (JSON, CSV)
- **Deletion:** Data deleted within commercially reasonable period after termination (per DPA)
- **Security:** Administrative, technical, and physical safeguards per industry standards

### Liability Protections

**Liability Caps (Section 16):**

- **General Cap:** 3 months of fees for the affected service
- **Data Breach Cap:** 2x the 3-month fees for unauthorized disclosure of Customer Data
- **Exclusions:** No cap on payment obligations, fraud, or willful misconduct

### Audit Trail

Every user consent on the Umaku platform includes:

- User email address at time of acceptance
- Document name and version (e.g., "umaku_terms_and_conditions v1.0")
- Exact GitHub URL to the immutable document version
- IP address (with proxy/CDN handling)
- User agent (browser identification)
- UTC timestamp of acceptance
- Method of acceptance (clickwrap)
- Consent status (active/withdrawn)

This provides a complete, legally-defensible audit trail meeting GDPR Article 7 requirements.

## 🚀 For Developers

### Referencing Documents

When integrating with the Umaku platform:

```python
# Get the latest version URL
latest_url = "https://umaku.ai/terms-and-conditions"

# Get a specific version URL (for audit/compliance)
version_url = "https://github.com/omdena-ai-cloud/umaku-legal-agreements/blob/main/terms-and-conditions/v1.0.md"
```

## ⚖️ Legal Notice

These documents constitute legally binding agreements between users and Omdena Inc. By using the Umaku platform, you agree to be bound by the terms in the current version of these documents.

**Last Repository Update:** February 12, 2026
**Maintained By:** Omdena Inc. Tech Team
