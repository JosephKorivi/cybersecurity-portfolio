# Lab 03: Unprotected Admin Functionality

## 1. Lab Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | Access Control |
| Difficulty | Apprentice |
| Lab Status | Successfully Solved |
| Vulnerability | Broken Access Control |
| Attack Type | Unauthorized Administrative Access |
| Tool Used | Burp Suite |

### Objective

The objective of this lab was to identify and access an unprotected administrative panel.

The goal was to discover the hidden administrative endpoint, access the administrative functionality without proper authorization, and delete the user `carlos`.

## 2. Lab Description

The application contains an administrative panel that is not adequately protected by access control mechanisms.

The administrative functionality is accessible through a specific URL path that is not immediately visible through normal application navigation.

The application also exposes information through its `robots.txt` file, which reveals the location of the administrative panel.

By identifying this path and navigating to the administrative interface, an unauthorized user can access administrative functionality and perform privileged operations.

## 3. Lab Environment

**Platform:** PortSwigger Web Security Academy

**Authenticated User:**

```text
Username: wiener
Password: peter
```

**Initial Administrative Endpoint Tested:**

```text
/admin
```

**Discovered Administrative Endpoint:**

```text
/administrator-panel
```

**Target User:**

```text
carlos
```

## 4. Vulnerability Identification

After accessing the application, I initially attempted to locate the administrative panel using the common `/admin` endpoint.

However, the application returned a not-found response.

Instead of stopping there, I followed a structured testing approach and investigated whether the application exposed any information about hidden or restricted directories.

I examined the application's `robots.txt` file and discovered a reference to the administrative panel.

This revealed a potentially sensitive endpoint that was not linked through the normal application interface.

## 5. Tools Used

- Burp Suite Community Edition
- Burp Repeater
- Web Browser
- PortSwigger Web Security Academy

## 6. Exploitation Methodology

### Step 1: Access the Application

Opened the lab application and observed its available functionality.

Authenticated using the provided credentials:

```text
Username: wiener
Password: peter
```

### Step 2: Identify the Administrative Endpoint

Initially attempted to access the commonly used administrative path:

```text
/admin
```

The application returned a not-found response.

This indicated that the administrative panel was located somewhere else.

### Step 3: Inspect the robots.txt File

Used Burp Suite to intercept the HTTP request and sent it to Burp Repeater for further testing.

Modified the request path to:

```http
GET /robots.txt HTTP/1.1
```

Inspected the server response and identified a reference to the administrative directory.

The discovered path was:

```text
/administrator-panel
```

This demonstrated how publicly accessible configuration-related files can reveal sensitive application paths.

### Step 4: Access the Administrative Panel

Navigated to the discovered endpoint:

```text
/administrator-panel
```

The application displayed the administrative interface without enforcing adequate authorization checks.

This confirmed that the administrative functionality was accessible to an unauthorized user.

### Step 5: Delete the Target User

Inspected the administrative panel and identified the user management functionality.

Located the target user:

```text
carlos
```

Executed the delete operation against the target user.

The application displayed a successful deletion message.

PortSwigger confirmed that the lab was successfully solved.

## 7. Technical Analysis

### Root Cause

The application failed to implement proper server-side authorization checks for its administrative functionality.

Although the administrative endpoint was not directly exposed through normal application navigation, it could be discovered through the publicly accessible `robots.txt` file.

The application relied on the endpoint being difficult to discover rather than enforcing actual access control.

### Attack Flow

```text
Access the Application
         |
         v
Try /admin
         |
         v
Endpoint Not Found
         |
         v
Inspect robots.txt
         |
         v
Discover Hidden Admin Path
         |
         v
/administrator-panel
         |
         v
Access Admin Functionality
         |
         v
Delete User: carlos
         |
         v
     Lab Solved
```

### Security Classification

| Standard | Classification |
|---|---|
| OWASP Top 10 (2021) | A01: Broken Access Control |
| CWE-862 | Missing Authorization |
| CWE-200 | Exposure of Sensitive Information to an Unauthorized Actor |
| Vulnerability Type | Unprotected Administrative Functionality |
| Security Impact | Unauthorized Administrative Access |

## 8. Security Impact

If this vulnerability existed in a production environment, an attacker could potentially:

- Discover hidden administrative endpoints.
- Access administrative functionality without authorization.
- Delete or modify user accounts.
- Perform unauthorized administrative operations.
- Compromise the confidentiality and integrity of application data.

The actual impact depends on the administrative operations exposed by the application.

## 9. Recommended Mitigations

1. **Implement Server-Side Authorization:** Enforce authentication and role-based authorization checks on every administrative endpoint.

2. **Protect Administrative Functionality:** Ensure that administrative operations are accessible only to authorized users.

3. **Do Not Rely on Hidden URLs:** Security must not depend on attackers being unable to discover administrative endpoints.

4. **Review robots.txt:** Avoid exposing sensitive internal paths through publicly accessible robots.txt files.

5. **Perform Access Control Testing:** Regularly test administrative endpoints using accounts with different privilege levels.

## 10. Key Learning Outcomes

Through this practical exercise, I learned:

- How to identify unprotected administrative functionality.
- How to investigate publicly accessible robots.txt files.
- How Burp Repeater helps inspect and test HTTP requests.
- How hidden administrative endpoints can be discovered.
- Why obscuring administrative URLs is not a substitute for authorization.
- Why server-side access control is essential for protecting privileged functionality.

## 11. Conclusion

Successfully identified and exploited an unprotected administrative panel.

Initially, the `/admin` endpoint returned a not-found response. By investigating the publicly accessible `robots.txt` file using Burp Suite Repeater, I discovered the actual administrative endpoint at `/administrator-panel`.

The application failed to enforce adequate authorization checks, allowing access to administrative functionality and enabling deletion of the target user `carlos`.

This exercise demonstrated why administrative endpoints must always be protected through proper server-side authorization rather than relying on hidden URLs.

**Final Result: Successfully Solved.**

---

## References

- [PortSwigger Web Security Academy – Access Control](https://portswigger.net/web-security/access-control)
- [OWASP Top 10 – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [CWE-862 – Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [CWE-200 – Exposure of Sensitive Information](https://cwe.mitre.org/data/definitions/200.html)

**Practice Area:** Web Application Penetration Testing

**Category:** Access Control

**Difficulty:** Apprentice
