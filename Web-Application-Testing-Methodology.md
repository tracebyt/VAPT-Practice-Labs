
# Web Application Penetration Testing Methodology

## 1. Overview

This document outlines a structured methodology for conducting web application security assessments, covering application mapping, vulnerability identification, manual validation, risk assessment, reporting and remediation.

The methodology is aligned with the OWASP Web Security Testing Guide (WSTG) and OWASP Top 10.

## 2. Scope and Assessment Planning

- Identify authorized target applications and endpoints.
- Define assessment objectives and testing boundaries.
- Understand application architecture and functionality.
- Identify available user roles and access privileges.
- Establish testing constraints and rules of engagement.

## 3. Reconnaissance and Application Mapping

- Identify application technologies and frameworks.
- Analyze HTTP requests and responses.
- Review exposed directories, files and endpoints.
- Identify application entry points and input parameters.
- Map application functionality and user workflows.
- Review exposed information and security headers.

## 4. Authentication Testing

- User enumeration
- Password policy assessment
- Account lockout and rate limiting
- Password reset functionality
- Multi-factor authentication controls
- Authentication bypass assessment

## 5. Authorization and Access Control Testing

- Horizontal privilege escalation
- Vertical privilege escalation
- Insecure Direct Object References (IDOR)
- Role-based access control validation
- Unauthorized access to restricted functionality

## 6. Session Management Testing

- Session token configuration
- Cookie security attributes
- Session expiration and timeout
- Session invalidation after logout
- Session fixation
- Cross-Site Request Forgery (CSRF)

## 7. Input Validation Testing

Assess application input handling and validate potential vulnerabilities, including:

- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- Path Traversal
- Insecure File Upload
- Server-Side Request Forgery (SSRF)
- XML External Entity Injection (XXE)
- Server-Side Template Injection (SSTI)

## 8. Business Logic Testing

- Application workflow validation
- Business rule enforcement
- Input and transaction integrity
- Functionality misuse
- Unauthorized modification of application data

## 9. Security Configuration Review

- HTTP security headers
- SSL/TLS configuration
- Cross-Origin Resource Sharing (CORS)
- Sensitive information disclosure
- Verbose error messages
- Exposed administrative interfaces
- Insecure default configurations

## 10. Vulnerability Validation and Risk Assessment

- Manually validate identified findings.
- Eliminate false positives.
- Assess exploitability and security impact.
- Consider application context and business impact.
- Classify vulnerabilities using CVSS and contextual risk assessment.

## 11. Vulnerability Reporting

Each vulnerability report should include:

| Field | Description |
|---|---|
| Vulnerability Title | Name of the identified vulnerability |
| Severity | Critical, High, Medium, Low or Informational |
| CVSS Score | Applicable standardized risk score |
| CWE Reference | Relevant weakness classification |
| Affected Component | Vulnerable endpoint or functionality |
| Description | Technical explanation of the vulnerability |
| Proof of Concept | Evidence demonstrating the finding |
| Impact | Potential technical and business consequences |
| Remediation | Recommended corrective measures |
| Status | Open, Remediated or Retest Required |

## 12. Remediation and Retesting

- Review implemented remediation measures.
- Revalidate previously identified vulnerabilities.
- Verify that fixes address the underlying security weakness.
- Document retest results and remaining risks.
- Update vulnerability status accordingly.


## 13. Tools and Technologies

| Category | Tools | Purpose |
|---|---|---|
| Web Application Testing | Burp Suite | Manual security testing and vulnerability validation |
| DAST | OWASP ZAP, Burp Suite Professional | Dynamic application security testing |
| API Security | Postman, cURL | API request and response analysis |
| Network Assessment | Nmap, Nessus | Network discovery and vulnerability assessment |
| Traffic Analysis | Wireshark | Network packet capture and protocol analysis |
| Reconnaissance and Fuzzing | Gobuster, ffuf | Content discovery and input testing |
| Vulnerability Scanning | Nuclei, Nikto | Automated vulnerability identification |
| Vulnerability Validation | SQLmap, Metasploit | Controlled vulnerability validation |
| SSL/TLS Assessment | SSLScan, testssl.sh | Transport security assessment |
| Scripting and Automation | Python, Bash | Security task automation |
| Version Control | Git, GitHub | Documentation and version management |

The tools listed represent a reference toolkit. Tool selection depends on the assessment scope, application architecture and testing requirements.


## 14. References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [MITRE CWE](https://cwe.mitre.org/)
- [FIRST CVSS](https://www.first.org/cvss/)

---

All practical assessments are conducted in authorized testing environments for security research and educational purposes.
