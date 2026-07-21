# 📊 Cloud Security Posture Dashboard

*By S. Naz · Cybersecurity, Cloud & AI Security Leader*

A single-pane view of security posture drift across AWS accounts — built for teams tired of chasing findings across a dozen consoles.

![CSPM](https://img.shields.io/badge/CSPM-1F4E79?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-FF9900&logo=amazonwebservices&logoColor=white?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-844FBA&logo=terraform&logoColor=white?style=flat-square) ![Dashboard](https://img.shields.io/badge/Dashboard-00A36C?style=flat-square)

## What's Inside

- Multi-account misconfiguration scanning against CIS and custom org-specific policies
- Drift alerts when a previously-compliant resource falls out of baseline
- Trend view of posture score over time per account and per team
- Exportable evidence for audit season instead of screenshotting consoles

## Key Practices

- Every finding links back to the exact Terraform resource or console change that caused it
- Noise control: findings are deduplicated and grouped by root cause, not listed one-by-one per resource

## Status

- Actively maintained — adding multi-cloud support beyond AWS.

---

*Part of the [devsecforge](https://github.com/devsecforge/devsecforge) open security program — framework-mapped, hands-on, and actively growing.*
