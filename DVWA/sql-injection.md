
# SQL Injection – DVWA

## 1. Vulnerability Overview

| Parameter | Details |
|---|---|
| Finding ID | VAPT-001 |
| Vulnerability | SQL Injection (SQLi) |
| Severity | High (Indicative) |
| CWE | CWE-89 |
| OWASP Classification | A03:2021 – Injection |
| Affected Application | Damn Vulnerable Web Application (DVWA) |
| Affected Parameter | User ID |
| Security Level | Low |
| Finding Status | Confirmed |
| Remediation Status | Not Applicable – Controlled Lab |

## 2. Vulnerability Description

The application fails to safely handle user-supplied input in the User ID field before processing database queries.

This allows manipulated input to alter the intended behavior of the SQL query, resulting in unauthorized retrieval of database records.

## 3. Testing Environment

- Operating System: Kali Linux
- Target Application: DVWA
- Web Server: Apache2
- Testing Method: Manual Security Testing
- Environment: Authorized Local Lab

## 4. Steps to Reproduce

1. Log in to the DVWA application.
2. Set the application security level to Low.
3. Navigate to the SQL Injection module.
4. Submit the SQL injection test payload in the User ID field.
5. Observe the records returned by the application.

## 5. Proof of Concept

**Payload:**

```sql
1' OR '1'='1
```

**Expected Behavior:**

The application should return only the requested user record or reject invalid input.

**Observed Behavior:**

The application returned multiple user records, confirming that the supplied input altered the intended SQL query behavior.

## 6. Security Impact

Successful exploitation may result in:

- Unauthorized disclosure of database records.
- Exposure of sensitive user information.
- Compromise of data confidentiality.
- Potential modification or deletion of database records, depending on database permissions and query context.

The observed impact during this assessment was unauthorized retrieval of multiple user records. Database modification and deletion were not tested.

## 7. Severity Justification

An indicative High severity is assigned because the vulnerability permits manipulation of database queries and unauthorized retrieval of user records.

The actual severity in a production environment would depend on authentication requirements, data sensitivity, database permissions, and application exposure.

## 8. Remediation Recommendations

- Implement parameterized queries or prepared statements.
- Enforce server-side input validation.
- Avoid constructing SQL queries through string concatenation.
- Apply the principle of least privilege to database accounts.
- Implement secure database error handling.
- Conduct security testing after remediation.

## 9. References

- [CWE-89 – SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Assessment Scope:** Authorized local lab environment.
