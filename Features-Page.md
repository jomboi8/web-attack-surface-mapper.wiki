# Features

APGUARD provides a set of automated vulnerability scanning capabilities designed for web applications.

---

## Vulnerability Detection

### SQL Injection

Detects error-based SQL injection vulnerabilities across major database engines:

* MySQL
* PostgreSQL
* MSSQL
* Oracle
* JDBC-based drivers

---

### Cross-Site Scripting (XSS)

APGUARD identifies reflected XSS vulnerabilities by injecting payloads and checking if they are returned in the HTTP response.

Example payload:

```
<script>alert(1)</script>
```

---

### Local File Inclusion (LFI)

Detects attempts to include system files such as:

```
/etc/passwd
C:\Windows\win.ini
```

---

### Security Misconfigurations

Checks for common misconfigurations such as:

* Directory listing enabled
* Server version disclosure
* Exposed server headers

---

## Scan Profiles

Two scan profiles are available.

### Full Scan

Checks for:

* SQL Injection
* Cross-Site Scripting
* Local File Inclusion
* Misconfiguration

---

### Quick Scan

Checks only:

* SQL Injection
* Cross-Site Scripting

Quick scans are faster and useful for frequent testing.

---

## Reporting

APGUARD generates structured vulnerability reports including:

* vulnerability type
* severity level
* affected endpoint
* payload used
* description

Reports can be exported as:

* CSV
* PDF
