# Lab 04: Unprotected Admin Functionality with Unpredictable URL

## 1. Lab Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | Access Control |
| Difficulty | Apprentice |
| Lab Status | Successfully Solved |
| Vulnerability | Broken Access Control |
| Attack Type | Unauthorized Administrative Access |
| Technique | HTML Source Code Inspection |
| Tool Used | Web Browser |

### Objective

The objective of this lab was to discover an administrative panel located at an unpredictable URL and access it without proper authorization.

The goal was to locate the hidden administrative endpoint, access the administrative functionality, and delete the user `carlos`.

## 2. Lab Description

The application contains an administrative panel located at an unpredictable URL.

Although the endpoint is not directly accessible through normal application navigation, its location is disclosed somewhere within the application.

The application does not properly protect the administrative functionality with server-side authorization checks.

By inspecting the webpage's source code, an attacker can discover the hidden administrative URL and potentially access the administrative functionality without authorization.

## 3. Lab Environment

**Platform:** PortSwigger Web Security Academy

**Target User:**

```text
carlos
```

**Target Functionality:**

```text
Administrative Panel
```

**Administrative Endpoint:**

Discovered through webpage source code inspection.

## 4. Vulnerability Identification

During the initial assessment, I followed the fundamental principles of access control testing.

Instead of relying only on visible application links, I investigated the webpage's underlying HTML source code.

While inspecting the source, I identified a reference to the administrative panel's unpredictable URL.

This revealed that the application was disclosing the location of sensitive administrative functionality through client-side source code.

## 5. Tools Used

- Web Browser
- Browser Developer Tools
- HTML Source Code Inspection
- PortSwigger Web Security Academy

## 6. Exploitation Methodology

### Step 1: Access the Application

Opened the PortSwigger lab application and examined its available functionality.

Observed the application interface and looked for possible references to administrative functionality.

### Step 2: Inspect the Webpage Source Code

Opened the webpage's source code using the browser's View Page Source functionality.

Inspected the HTML source to identify hidden paths and references to administrative functionality.

During this inspection, discovered the unpredictable administrative URL.

### Step 3: Identify the Hidden Administrative Endpoint

Located the administrative panel reference within the webpage's source code.

The discovered URL was not directly exposed through the normal application navigation.

This demonstrated how client-side source code can disclose sensitive application endpoints.

### Step 4: Access the Administrative Panel

Navigated to the discovered administrative URL.

The application displayed the administrative interface without properly enforcing authorization checks.

This confirmed that the administrative functionality was accessible without appropriate privilege validation.

### Step 5: Delete the Target User

Inspected the administrative interface and located the user management functionality.

Identified the target user:

```text
carlos
```

Executed the delete operation against the target user.

The application displayed a successful deletion message.

PortSwigger confirmed that the lab was successfully solved.

## 7. Technical Analysis

### Root Cause

The application disclosed the location of its administrative panel through client-side source code.

More importantly, the administrative functionality lacked proper server-side authorization checks.

Although the URL was unpredictable, discovering it allowed an unauthorized user to access privileged functionality.

The application relied on obscurity rather than enforcing actual access control.

### Attack Flow

```text
Access the Application
         |
         v
Inspect HTML Source Code
         |
         v
Identify Hidden Admin URL
         |
         v
Navigate to Admin Endpoint
         |
         v
Access Administrative Panel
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

If this vulnerability existed in a production application, an attacker could potentially:

- Discover hidden administrative endpoints.
- Access restricted administrative functionality.
- Perform unauthorized administrative operations.
- Delete or modify user accounts.
- Compromise the confidentiality and integrity of application data.

The actual impact depends on the administrative functionality exposed by the application.

## 9. Recommended Mitigations

1. **Implement Server-Side Authorization:** Validate the user's permissions on every administrative request.

2. **Protect Administrative Endpoints:** Ensure that only authenticated and authorized administrators can access privileged functionality.

3. **Do Not Rely on Security Through Obscurity:** An unpredictable URL should never be considered an access control mechanism.

4. **Review Client-Side Information Disclosure:** Avoid unnecessarily exposing sensitive internal application paths in publicly accessible source code.

5. **Perform Access Control Testing:** Test administrative functionality using accounts with different privilege levels.

## 10. Key Learning Outcomes

Through this practical exercise, I learned:

- How to inspect webpage source code during security assessments.
- How hidden administrative endpoints can be disclosed through HTML source code.
- How to discover unpredictable URLs.
- How to identify unprotected administrative functionality.
- Why security through obscurity is insufficient.
- Why server-side authorization is essential for protecting administrative operations.

## 11. Conclusion

Successfully identified and exploited an unprotected administrative panel with an unpredictable URL.

By inspecting the webpage's HTML source code, I discovered the hidden administrative endpoint and accessed the administrative functionality without proper authorization.

I then used the administrative panel to delete the target user `carlos`, successfully completing the lab.

This exercise demonstrated why applications must implement proper server-side authorization instead of relying on hidden or unpredictable administrative URLs.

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
