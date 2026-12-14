# Lab 01: User Role Controlled by Request Parameter

## 1. Lab Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | Access Control |
| Difficulty | Apprentice |
| Lab Status | Successfully Solved |
| Vulnerability | Broken Access Control |
| Attack Type | Privilege Escalation |
| Tool | Burp Suite |

### Objective

The objective of this lab was to exploit an insecure access control mechanism that identifies administrators using a forgeable cookie.

The goal was to access the restricted `/admin` panel and use the administrative functionality to delete the user `carlos`.

## 2. Lab Description

The application uses a client-side cookie to determine whether an authenticated user has administrative privileges.

The administrative status is controlled through a cookie parameter that can be modified by the user.

By manipulating this cookie, an authenticated user may be able to escalate their privileges and access restricted administrative functionality.

**Provided Credentials:**

- Username: `wiener`
- Password: `peter`

**Target Endpoint:**

`/admin`

## 3. Vulnerability Identification

During the initial application assessment, I authenticated using the provided credentials and inspected the application's HTTP requests through Burp Suite.

While examining the request headers, I identified a client-side administrative cookie.

The application relied on this cookie to determine the user's administrative privileges.

This indicated a potential Broken Access Control vulnerability because authorization decisions appeared to depend on a value controlled by the client.

## 4. Tools and Technologies

- **Burp Suite Community Edition:** Intercepting and analyzing HTTP requests and responses.
- **Web Browser Developer Tools:** Inspecting and modifying browser cookies.
- **PortSwigger Web Security Academy:** Vulnerable application and testing environment.

## 5. Exploitation Methodology

### Step 1: Authenticate to the Application

Logged into the lab application using the provided credentials.

**Credentials:**

```text
Username: wiener
Password: peter
```

After successful authentication, I accessed the application as a normal authenticated user.

### Step 2: Intercept HTTP Requests Using Burp Suite

Opened Burp Suite and configured the browser to send application traffic through the Burp Proxy.

Intercepted the HTTP requests and examined the request headers, particularly the Cookie header.

Identified the administrative cookie used by the application.

### Step 3: Test the Administrative Endpoint

Modified the request path to access the administrative endpoint:

```http
GET /admin HTTP/1.1
```

Observed the server response in Burp Suite.

The response returned:

```http
HTTP/1.1 200 OK
```

This confirmed that the endpoint responded successfully, but further inspection was necessary to establish whether administrative access was authorized.

### Step 4: Manipulate the Administrative Cookie

Opened the browser's Developer Tools and navigated to the Application/Storage section.

Located the administrative cookie and inspected its value.

**Original cookie value:**

```text
Admin=false
```

Modified the cookie value to:

```text
Admin=true
```

This was an attempt to escalate the authenticated user's privileges by manipulating the client-side authorization parameter.

### Step 5: Access the Administrative Panel

After modifying the cookie, navigated to the administrative endpoint:

```text
/admin
```

The application accepted the modified cookie and displayed the administrative panel.

This confirmed that the application trusted the client-controlled administrative parameter without properly validating the user's privileges on the server side.

### Step 6: Delete the Target User

Once administrative access was obtained, located the user management functionality.

Identified the target user:

```text
carlos
```

Executed the delete operation against the target user.

The application confirmed successful completion of the lab.

## 6. Technical Analysis

### Root Cause

The application relied on a client-controlled cookie to determine whether an authenticated user had administrative privileges.

The absence of proper server-side authorization validation allowed a normal authenticated user to manipulate their role and gain unauthorized administrative access.

### Attack Flow

```text
Normal User Authentication
          |
          v
Inspect HTTP Requests
          |
          v
Identify Admin Cookie
          |
          v
Modify Admin=false
       to Admin=true
          |
          v
Request /admin
          |
          v
Administrative Access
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
| CWE-639 | Authorization Bypass Through User-Controlled Key |
| Security Impact | Privilege Escalation |

## 7. Security Impact

If this vulnerability existed in a production environment, an attacker with a normal authenticated account could potentially:

- Escalate privileges to administrator level.
- Access restricted administrative interfaces.
- Perform unauthorized administrative operations.
- Modify or delete other users' accounts.
- Compromise the confidentiality and integrity of application data.

The actual impact would depend on the administrative functionality exposed by the application.

## 8. Recommended Mitigations

1. **Implement Server-Side Authorization:** Validate user roles and permissions on the server for every privileged request.

2. **Avoid Trusting Client-Controlled Roles:** Never use an editable client-side cookie value as the sole source of authorization.

3. **Secure Session Management:** Store session and authorization information securely and validate it against trusted server-side data.

4. **Apply Least Privilege:** Ensure users receive only the permissions necessary for their responsibilities.

5. **Perform Access Control Testing:** Regularly test administrative endpoints to identify unauthorized access and privilege escalation vulnerabilities.

## 9. Key Learning Outcomes

Through this practical exercise, I learned:

- How client-side cookie manipulation can lead to privilege escalation.
- How to inspect HTTP requests and responses using Burp Suite.
- How to identify insecure authorization mechanisms.
- How to test restricted administrative endpoints.
- Why server-side authorization validation is essential for web application security.

## 10. Conclusion

Successfully exploited a Broken Access Control vulnerability by manipulating a client-side administrative cookie.

By changing the administrative cookie from `Admin=false` to `Admin=true`, I was able to access the restricted administrative panel and delete the target user `carlos`.

This exercise demonstrated how trusting client-controlled authorization parameters can expose administrative functionality to unauthorized users.

**Final Result: Successfully Solved.**

---

## References

- [PortSwigger Web Security Academy – Access Control](https://portswigger.net/web-security/access-control)
- [OWASP Top 10 – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [CWE-862 – Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [CWE-639 – Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)

**Practice Area:** Web Application Penetration Testing

**Category:** Access Control

**Difficulty:** Apprentice
