# VAPT-Practice-Labs

A collection of practical web application security assessments,
vulnerability testing scenarios, and technical documentation
based on controlled lab environments.

## Objectives

- Identify and validate web application vulnerabilities.
- Understand vulnerability behavior and root causes.
- Assess potential security impact.
- Document proof of concept and remediation strategies.

## Vulnerability Coverage

| Vulnerability | Application | Status |
|---|---|---|
| SQL Injection | DVWA | Completed |
| Reflected XSS (GET) | bWAPP | Completed |
| Reflected XSS (POST) | bWAPP | Completed |
| Stored XSS (Low Security) | bWAPP | Completed |
| Stored XSS (High Security) | bWAPP | Tested - Not Reproduced |

## Tools & Environment

- Burp Suite
- Kali Linux
- Firefox Developer Tools
- DVWA
- bWAPP (Bee-box)

## Documentation

- [SQL Injection - DVWA](DVWA/sql-injection.md)
- [Cross-Site Scripting - bWAPP](bWAPP/xss-reflected.md)
- [Screenshots](screenshots/)

## Testing Methodology

1. Identify application entry points.
2. Analyze input handling and application behavior.
3. Perform vulnerability testing.
4. Validate findings and collect evidence.
5. Assess potential impact.
6. Recommend remediation.

## Disclaimer

All security testing documented in this repository is performed 
in authorized, controlled lab environments for educational
and professional development purposes.
