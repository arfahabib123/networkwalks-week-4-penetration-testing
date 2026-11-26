# Mediroza General Hospital – Web Application Penetration Testing

**Project:** Networkwalks Week 4 – Penetration Testing  
**Target:** Mediroza General Hospital  
**Assessment Type:** Black-Box Web Application Penetration Testing  
**Author:** Arfa Habib  
**Organization:** Networkwalks  
**Environment:** Kali Linux  
**Project Status:** Completed  

---

## 🔐 Project Overview

This project was completed as part of the **Networkwalks Week 4 Penetration Testing Project**. The purpose of this assessment was to evaluate the security of the Mediroza General Hospital web application through an authorized black-box penetration testing exercise.

The assessment involved examining website security, testing authentication mechanisms, investigating restricted patient reports, evaluating PDF password protection, and identifying publicly accessible server resources.

During the assessment, several security weaknesses were identified that could potentially expose confidential medical, employee, and organizational information.

## 🎯 Project Objectives

The main objectives of this penetration testing assessment were:

- Perform initial reconnaissance of the target website.
- Identify publicly exposed directories and application entry points.
- Examine the security of the Patient Portal login system.
- Investigate SQL injection-related authentication vulnerabilities.
- Assess access restrictions around confidential laboratory reports.
- Examine PDF encryption and password protection.
- Investigate information disclosed through `robots.txt`.
- Identify publicly accessible database backup files.
- Analyze exposed employee and shareholder information.
- Document security findings and suggest appropriate remediation measures.

## 🔍 Methodology & Assessment Phases

The assessment was organized into four major phases.

### 1. Initial Reconnaissance and Access Assessment

- Conducted initial reconnaissance of the target website.
- Located the Patient Portal login functionality.
- Examined authentication behavior and tested SQL injection-related weaknesses.
- Identified an authentication bypass condition.
- Investigated access to the restricted patient reporting interface.
- Retrieved three encrypted laboratory PDF reports during the authorized exercise.

### 2. PDF Analysis and Password Assessment

- Examined the downloaded laboratory PDF documents.
- Used a PDF hash extraction utility to obtain a password hash.
- Performed dictionary-based password testing.
- Successfully recovered the password of the first tested PDF document.
- Verified access to the protected laboratory report.

### 3. Information Disclosure and Database Exposure

- Examined the publicly accessible `robots.txt` file.
- Identified directory paths disclosed by the website.
- Investigated the exposed `/old/` directory.
- Discovered an accessible SQL database backup.
- Examined the database structure and relevant tables.
- Identified employee salary and personal information exposure.
- Reviewed shareholder records and ownership information.

### 4. Reporting and Risk Assessment

- Organized the identified security vulnerabilities.
- Evaluated their potential impact on the organization.
- Assigned severity levels to the findings.
- Prepared recommendations for improving application security.
- Compiled the final penetration testing report with supporting evidence.

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Firefox | Web application assessment |
| PDF Hash Extraction Utility | PDF password hash extraction |
| Dictionary Attack Tool | PDF password security testing |
| robots.txt | Website reconnaissance |
| SQL Database Backup | Database structure and information analysis |

## 🚨 Key Security Findings

The assessment identified the following vulnerabilities and security weaknesses:

| ID | Security Finding | Severity |
|---|---|---|
| F-01 | SQL Injection / Authentication Bypass | Critical |
| F-02 | Unauthorized Patient Report Access | Critical |
| F-03 | Weak PDF Password Protection | High |
| F-04 | Information Disclosure Through robots.txt | Medium |
| F-05 | Exposed Directory Listing and Database Backup | Critical |
| F-06 | Employee Salary and Personal Information Exposure | Critical |
| F-07 | Shareholder Information Exposure | High |

##📋 Important Observations

**SQL Injection:** The Patient Portal demonstrated authentication behavior consistent with SQL injection, potentially allowing unauthorized access to restricted functionality.

**Patient Report Exposure:** Three protected laboratory PDF reports were retrieved through the restricted reporting interface.

**Weak PDF Protection:** Dictionary-based password testing successfully recovered the password of the first tested PDF document.

**Information Disclosure:** The website's `robots.txt` file revealed directory paths that provided useful reconnaissance information.

**Database Backup Exposure:** An exposed directory listing made an SQL database backup publicly accessible.

**Employee Data Exposure:** The database backup contained 30 employee records, including salary and personal information fields.

**Shareholder Data Exposure:** The backup also contained 10 shareholder records, including ownership percentages and share classifications.

## ⚠️ Potential Security Impact

The identified vulnerabilities could result in:

- Unauthorized access to confidential patient laboratory reports.
- Exposure of personally identifiable information.
- Disclosure of employee salary and personal records.
- Unauthorized access to confidential shareholder information.
- Increased risk of identity theft and targeted phishing attacks.
- Damage to organizational reputation and potential regulatory consequences.

**Overall Risk Assessment: CRITICAL**

## Security Recommendations

The following measures are recommended to improve the security of the web application:

1. Use prepared statements and parameterized queries to prevent SQL injection.
2. Strengthen authentication mechanisms and implement secure session management.
3. Apply server-side authorization checks to all restricted resources.
4. Enforce patient-specific access controls for medical reports.
5. Use strong passwords and modern encryption standards for sensitive PDF documents.
6. Avoid disclosing sensitive directory information through public resources.
7. Disable directory listing on web servers.
8. Remove database backups from publicly accessible directories.
9. Encrypt sensitive employee and shareholder information.
10. Implement role-based access control (RBAC).
11. Conduct regular vulnerability assessments and security configuration reviews.

## Learning Outcomes

Through this project, I developed practical knowledge and experience in:

- Web application penetration testing.
- Website reconnaissance and attack surface identification.
- Authentication security assessment.
- SQL injection vulnerability analysis.
- PDF encryption and password security assessment.
- Information disclosure and exposed resource investigation.
- Database backup security analysis.
- Security risk evaluation and technical reporting.
- Preparing remediation recommendations.

## Project Documentation and Evidence

The repository includes the final assessment report, supporting technical evidence, and remediation documentation.

**Final Penetration Testing Report:**  
See the `report/` directory for the complete penetration testing report.

**Technical Evidence:**

- M1 – Initial Access: Reconnaissance, authentication testing, and Patient Portal assessment.
- M2 – PDF Analysis: PDF hash extraction and password security assessment.
- M3 – Data Exposure: `robots.txt` investigation, exposed directories, and database backup analysis.

**Remediation Documentation:**  
See `docs/remediation-recommendations.md` for suggested security improvements.

## Disclaimer

This project was performed as part of an authorized educational penetration testing exercise under the Networkwalks Week 4 project brief.

All assessment activities were conducted within the defined project scope. This repository is maintained for educational and portfolio purposes. The techniques discussed should only be used on systems where explicit authorization has been provided.

---

**Project by Arfa Habib**  
Cybersecurity Learner | Networkwalks Week 4 Project
