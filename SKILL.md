---
name: fintech-compliance-evidence
description: Build audit-ready compliance evidence maps for fintech security programs. Use when Codex needs to map controls and artifacts to PCI DSS, SOC 2, ISO 27001, NIST CSF, OWASP ASVS, FAPI, internal policies, regulator requests, vendor reviews, or security due diligence.
---

# Fintech Compliance Evidence

## Purpose

Use this skill to convert security work into audit-ready evidence. It does not certify compliance; it organizes controls, owners, artifacts, gaps, and remediation.

## Evidence Map

Capture:

- Framework/control.
- Control intent.
- System/component.
- Owner.
- Evidence artifact.
- Evidence freshness.
- Test frequency.
- Exceptions.
- Gap/remediation.
- Auditor-ready note.

## Evidence Examples

- Access reviews.
- SSO/MFA configuration.
- Secret rotation records.
- KMS/HSM policy.
- Vulnerability scan results.
- SAST/DAST/IaC/SCA reports.
- Incident response exercises.
- Change management tickets.
- Architecture diagrams and data flow diagrams.
- Vendor/payment provider attestations.
- Backup and DR test records.
- Logging and retention policies.

## Output

Use:

`framework | control | artifact | owner | freshness | status | gap | next action`

Statuses:

- `ready`
- `needs update`
- `missing`
- `not applicable`
- `requires assessor`

## Rules

- Do not claim certification or compliance without assessor evidence.
- Keep evidence traceable to systems and dates.
- Link technical findings to control gaps.
