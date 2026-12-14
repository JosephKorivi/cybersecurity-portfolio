# Lab 02: User ID Controlled by Request Parameter

## 1. Lab Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | Access Control |
| Difficulty | Apprentice |
| Lab Status | Successfully Solved |
| Vulnerability | Insecure Direct Object Reference (IDOR) |
| Attack Type | Horizontal Privilege Escalation |
| Tool Used | Web Browser |

### Objective

The objective of this lab was to exploit a horizontal privilege escalation vulnerability in the user account functionality.

The goal was to access the account information of another user, `carlos`, retrieve their API key, and submit it as the lab solution.

## 2. Lab Description

The application contains a user account page that displays account information, including the username and API key.

The application uses a request parameter to identify which user's account information should be displayed.

The vulnerability occurs because the application does not properly verify whether the authenticated user is authorized to access the requested account.

By modifying the user ID parameter, an authenticated user can potentially access another user's account information.

## 3. Lab Environment

**Platform:** PortSwigger Web Security Academy

**Provided Credentials:**

```text
Username: wiener
Password: peter
```

**Target User:**

```text
carlos
```

**Target Information:**

```text
API Key belonging to carlos
```

## 4. Vulnerability Identification

After logging into the application using the provided credentials, I observed the website's behavior and examined the user account functionality.

I identified that the account page used a request parameter to determine which user's account information was displayed.

This suggested a potential access control weakness because the application appeared to rely on a user-controlled identifier without properly validating ownership or authorization.

## 5. Tools Used

- Web Browser
- PortSwigger Web Security Academy
- Browser URL and HTTP request inspection

## 6. Exploitation Methodology

### Step 1: Authenticate to the Application

Logged into the lab application using the provided credentials.

```text
Username: wiener
Password: peter
```

After successful authentication, I accessed my own account page.

### Step 2: Observe Application Behavior

Inspected the account page and observed how the application identified the currently requested user.

Noticed that the URL contained a user identifier as a request parameter.

The application used this parameter to retrieve and display account information.

### Step 3: Identify the Access Control Vulnerability

Based on the application's behavior, I identified that the user identifier could potentially be manipulated.

The application appeared to lack proper authorization validation when retrieving account information.

This indicated a potential Insecure Direct Object Reference (IDOR) vulnerability.

### Step 4: Manipulate the User ID Parameter

Modified the user identifier in the URL from my own username to the target username.

**Original user identifier:**

```text
wiener
```

**Modified user identifier:**

```text
carlos
```

This allowed me to request the account information associated with another user.

### Step 5: Access the Target User's Account Information

After modifying the request parameter, the application displayed the account page belonging to `carlos`.

The account page exposed sensitive information, including the user's API key.

This confirmed that the application allowed horizontal privilege escalation through an insecure authorization mechanism.

### Step 6: Retrieve and Submit the API Key

Copied the API key displayed on Carlos's account page.

Submitted the retrieved API key as the lab solution.

PortSwigger confirmed successful completion of the lab.

## 7. Technical Analysis

### Root Cause

The application failed to enforce proper server-side authorization checks when retrieving user account information.

It trusted a user-controlled request parameter to identify the requested account without verifying whether the authenticated user had permission to access that account.

### Attack Flow

```text
Authenticate as Wiener
         |
         v
Access Own Account
         |
         v
Identify User ID Parameter
         |
         v
Modify User ID
    wiener -> carlos
         |
         v
Access Carlos's Account
         |
         v
Retrieve API Key
         |
         v
Submit API Key
         |
         v
     Lab Solved
```

### Security Classification

| Standard | Classification |
|---|---|
| OWASP Top 10 (2021) | A01: Broken Access Control |
| CWE-639 | Authorization Bypass Through User-Controlled Key |
| CWE-862 | Missing Authorization |
| Vulnerability Type | IDOR |
| Security Impact | Unauthorized Access to User Data |

## 8. Security Impact

If this vulnerability existed in a production application, an attacker could potentially:

- Access other users' account information.
- Retrieve sensitive information such as API keys.
- Access private user data without authorization.
- Perform unauthorized actions on other users' accounts if similar weaknesses exist in other endpoints.
- Compromise the confidentiality of user information.

The actual impact depends on the sensitivity of the exposed information and the application's available functionality.

## 9. Recommended Mitigations

1. **Implement Server-Side Authorization:** Verify that the authenticated user is authorized to access the requested account.

2. **Enforce Object-Level Access Control:** Perform authorization checks whenever accessing user-specific resources.

3. **Avoid Trusting User-Controlled Identifiers:** Never assume that a user has permission to access an object simply because they know or provide its identifier.

4. **Use Secure API Design:** Ensure every API endpoint validates ownership and access permissions before returning sensitive information.

5. **Perform IDOR Testing:** Regularly test application endpoints by modifying object identifiers to identify unauthorized access.

## 10. Key Learning Outcomes

Through this practical exercise, I learned:

- How IDOR vulnerabilities occur in web applications.
- The difference between horizontal and vertical privilege escalation.
- How user-controlled request parameters can expose another user's information.
- How to identify insecure object-level authorization.
- Why server-side authorization checks are essential for protecting sensitive user data.

## 11. Conclusion

Successfully exploited an Insecure Direct Object Reference (IDOR) vulnerability caused by improper authorization validation.

By modifying the user identifier in the request parameter from `wiener` to `carlos`, I was able to access another user's account information and retrieve their API key.

This exercise demonstrated how insufficient object-level authorization can expose sensitive information and allow horizontal privilege escalation.

**Final Result: Successfully Solved.**

---

## References

- [PortSwigger Web Security Academy – Access Control](https://portswigger.net/web-security/access-control)
- [PortSwigger – IDOR Vulnerabilities](https://portswigger.net/web-security/access-control/idor)
- [OWASP Top 10 – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [CWE-639 – Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)

**Practice Area:** Web Application Penetration Testing

**Category:** Access Control

**Difficulty:** Apprentice
