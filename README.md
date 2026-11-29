# Medirozahospital_week4_target
# Mediroza General Hospital — Penetration Testing Report

![Hospital ](medirozahospital.PNG)

**Project:** Networkwalks Week 4  
**Batch:** B083  
**Assessment Type:** Black-Box Penetration Testing  
**Target:** Mediroza General Hospital  
**Duration:** 5 Days
**Permission :** Granted
![Hospital ](medirozahospital.PNG)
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



## 4.pdf protected file
File 1 
[📥 Click Here to View PDF](patient_report_1.pdf)


Password cracked:

![password](password1.png)



File details:

![staff detail ](labpdf1.png)


**File 2 **
[📥 Click Here to View PDF](patient_report_2.pdf)



Password cracked:

![password](password2.png)


File details:

![staff detail ](labpdf2.png)


File 3 
[📥 Click Here to View PDF](patient_report_3.pdf)


Password cracked:

![password](password3.png)


file details:

![staff detail ](labpdf3.png)



## 4. Key Finding — Exposed Database Backup

**Finding:** Publicly accessible SQL database backup.

**Affected resource:** An SQL backup file located in an old website directory.

##  Shareholder Database Exposure

The publicly accessible SQL backup contained a `shareholders` table.

### Database Structure

| Column | Description |
|---|---|
| id | Shareholder record ID |
| shareholder_name | Shareholder name |
| share_percent | Ownership percentage |
| shares_held | Number of shares |
| share_class | Share classification |

### Shareholder Analysis

The backup contained 10 shareholder records.

| Metric | Finding |
|---|---:|
| Total shareholder records | 10 |
| Highest individual ownership | 18% |
| Lowest individual ownership | 4% |
| Combined ownership | 100% |
| Share classifications | Ordinary and Preferential |

Individual shareholder identities and financial details are withheld from this public report for privacy reasons.

![staff detail ](shareholder_detail.png)

##  Employee Salary Information Exposure

The database backup also contained employee-related records.

### Employee Data Assessment

| Field | Assessment |
|---|---|
| Employee records | Identified |
| Employee names | Present in backup |
| Job designations | Present in backup |
| Contact information | Present in backup |
| Salary information | Requires verification |

### Staff Salary Summary

Exact salary figures were not established from the available screenshot and are therefore not reported.

| Employee ID | Designation | Salary |
|---|---|---|
| EMP-001 | Redacted | Not verified |
| EMP-002 | Redacted | Not verified |
| EMP-003 | Redacted | Not verified |

**Security Impact:** Exposure of employee records can create confidentiality and privacy risks.

![staff detail ](staff-detal.png)

## 6. Security Recommendations

1. Remove exposed SQL backups from public directories.
2. Restrict access to employee and shareholder databases.
3. Encrypt sensitive database backups.
4. Implement access controls and authentication.
5. Review historical backups for confidential information.
6. Conduct regular security audits.

**Evidence:** SQL backup screenshot and database schema review.

**Privacy:** Individual employee salaries and shareholder identities are excluded from this public repository.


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
Evidence 1:
![kali value ](kali_1.png)

Evidence 2:

![kali value ](kali_2.png)

Evidence 3:

![kali value ](kali_3.png)

Evidence 4:

![kali value ](kali_4.png)

Evidence 5:

![kali value ](ronot.txt.png)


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
