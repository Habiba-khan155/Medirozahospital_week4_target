# Medirozahospital_week4_target
# Mediroza General Hospital — Penetration Testing Report

**Project:** Networkwalks Week 4  
**Batch:** B083  
**Assessment Type:** Black-Box Penetration Testing  
**Target:** Mediroza General Hospital  
**Duration:** 5 Days
**Permission :** Granted
---

## 1. Project Overview

This project focuses on conducting a black-box penetration testing assessment of Mediroza General Hospital's web infrastructure.

The objective is to identify security weaknesses, assess information exposure, and document security findings with appropriate evidence and remediation recommendations.

## 2. Scope

- Website reconnaissance
- Web technology fingerprinting
- Authentication mechanism assessment
- Web application security assessment
- Publicly exposed file and backup assessment
- Database backup security review
- Security findings and recommendations

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WhatWeb | Website technology fingerprinting |
| Firefox Developer Tools | HTML inspection |
| Burp Suite Community | HTTP traffic analysis |
| SQL analysis tools | Database backup examination |
| Linux Terminal | Reconnaissance and file analysis |

## 4. Key Finding — Exposed Database Backup

**Finding:** Publicly accessible SQL database backup.

**Affected resource:** An SQL backup file located in an old website directory.

### Observations

During the assessment, a publicly accessible SQL backup was identified.

The backup contained database structure and records, including:

- Employee-related records
- Shareholder database table
- Shareholder names
- Share percentages
- Number of shares held
- Share classifications

### Security Impact

Exposure of database backups can lead to:

- Confidential business information disclosure
- Employee information exposure
- Unauthorized access to historical database records
- Privacy and confidentiality risks

**Risk Rating:** High — preliminary assessment, subject to validation of the exposure and data sensitivity.

## 5. Evidence

Evidence collected during the assessment:

- Screenshot of the publicly accessible SQL backup
- SQL database table structure
- Evidence of the shareholder table
- Evidence of employee-related records

**Privacy note:** Confidential employee and shareholder information is intentionally redacted from this repository.

## 6. Recommendations

1. Remove database backups from publicly accessible web directories.
2. Restrict access to sensitive backup files.
3. Store database backups outside the web root.
4. Implement proper access controls.
5. Review historical backup files.
6. Monitor unauthorized access attempts.
7. Conduct periodic security assessments.

## 7. Project Milestones

| Milestone | Description |
|---|---|
| M1 | Initial Access Assessment |
| M2 | PDF Encryption Assessment |
| M3 | Critical Data Exposure Assessment |
| M4 | Professional Pentest Report |

## 8. Disclaimer

This repository documents an educational penetration testing project.

All testing must be performed within explicitly authorized scope. No confidential patient, employee, or shareholder information is published in this repository.

---
