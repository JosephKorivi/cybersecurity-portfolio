# Lab 05: User Role Can Be Modified in User Profile

## 1. Lab Overview

| Attribute | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | Access Control |
| Difficulty | Apprentice |
| Lab Status | Successfully Solved |
| Vulnerability | Broken Access Control |
| Attack Type | Vertical Privilege Escalation |
| Technique | HTTP Request Parameter Manipulation |
| Tool Used | Burp Suite |

### Objective

The objective of this lab was to exploit an insecure user profile update mechanism that allows users to modify their own role.

The goal was to change the authenticated user's role ID to `2`, gain administrative privileges, access the `/admin` panel, and delete the user `carlos`.

## 2. Lab Description

The application contains an administrative panel at:

```text
/admin
```

Access to this panel is restricted to logged-in users whose role ID is `2`.

However, the application contains an insecure profile update mechanism that allows users to modify their account information.

The vulnerability occurs because the application accepts a user-controlled role parameter during profile updates without properly restricting changes to privileged attributes.

By manipulating the profile update request, an authenticated user can potentially modify their role and escalate their privileges.

## 3. Lab Environment

**Platform:** PortSwigger Web Security Academy

**Provided Credentials:**

```text
Username: wiener
Password: peter
```

**Target Administrative Endpoint:**

```text
/admin
```

**Required Administrative Role ID:**

```text
roleid=2
```

**Target User:**

```text
carlos
```

## 4. Vulnerability Identification

After logging into the application using the provided credentials, I inspected the account functionality.

I identified that the application allowed users to update their email address.

Instead of modifying the profile directly without inspecting the underlying request, I used Burp Suite to intercept the profile update request.

I sent the request to Burp Repeater to examine its parameters and server response.

During this investigation, I identified the role ID parameter and discovered that it could be manipulated through the profile update request.

This indicated a potential privilege escalation vulnerability caused by insufficient validation of user-controlled profile attributes.

## 5. Tools Used

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Web Browser
- PortSwigger Web Security Academy

## 6. Exploitation Methodology

### Step 1: Authenticate to the Application

Logged into the lab application using the provided credentials.

```text
Username: wiener
Password: peter
```

After successful authentication, accessed my account profile.

### Step 2: Update the Email Address

Navigated to the profile update functionality and submitted an email address update.

Intercepted the corresponding HTTP request using Burp Suite Proxy.

This provided an opportunity to inspect how the application handled profile modifications.

### Step 3: Analyze the Request Using Burp Repeater

Sent the intercepted email update request to Burp Repeater.

Examined the request body and the server response to understand the profile update mechanism.

During this analysis, identified the role ID associated with the current user.

The application used the role ID to determine the user's authorization level.

### Step 4: Manipulate the Role ID

Modified the profile update request body by changing the role ID to the administrative value.

**Required administrative role:**

```text
roleid=2
```

Resent the modified request through Burp Repeater.

Observed the server response and verified that the modified role ID was accepted.

This demonstrated that the application allowed a normal authenticated user to modify a privileged account attribute.

### Step 5: Access the Administrative Panel

After modifying the role ID, attempted to access the administrative endpoint:

```text
/admin
```

The application returned a successful response.

Navigated to the administrative panel through the browser and confirmed that administrative functionality was now accessible.

This confirmed successful vertical privilege escalation.

### Step 6: Delete the Target User

Inspected the administrative panel and located the user management functionality.

Identified the target user:

```text
carlos
```

Executed the delete operation against the target user.

The application displayed a successful deletion message.

PortSwigger confirmed that the lab was successfully solved.

## 7. Technical Analysis

### Root Cause

The application failed to properly restrict modifications to privileged user attributes during profile updates.

It accepted a client-controlled role ID without enforcing adequate server-side authorization checks.

This allowed a normal authenticated user to modify their own role and obtain administrative privileges.

### Attack Flow

```text
Authenticate as Wiener
         |
         v
Access User Profile
         |
         v
Update Email Address
         |
         v
Intercept Request
         |
         v
Send Request to Burp Repeater
         |
         v
Identify Role ID Parameter
         |
         v
Modify roleid to 2
         |
         v
Send Modified Request
         |
         v
Role Modification Accepted
         |
         v
Access /admin
         |
         v
Administrative Privileges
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
| CWE-269 | Improper Privilege Management |
| CWE-862 | Missing Authorization |
| Vulnerability Type | Privilege Escalation |
| Attack Type | Vertical Privilege Escalation |

## 8. Security Impact

If this vulnerability existed in a production application, an attacker with a normal authenticated account could potentially:

- Modify their own user role.
- Escalate privileges to administrator level.
- Access restricted administrative interfaces.
- Perform unauthorized administrative operations.
- Modify or delete other users' accounts.
- Compromise the confidentiality and integrity of application data.

The actual impact depends on the administrative permissions granted to the elevated account.

## 9. Recommended Mitigations

1. **Restrict Privileged Attributes:** Do not allow ordinary users to modify sensitive attributes such as role IDs through profile update functionality.

2. **Implement Server-Side Authorization:** Validate every privilege-changing operation against the authenticated user's permissions.

3. **Use Allowlisted Profile Fields:** Explicitly define which attributes users are permitted to update.

4. **Enforce Role-Based Access Control:** Only authorized administrators should be able to assign or modify user roles.

5. **Validate API Requests:** Never trust client-submitted role values or other privileged attributes.

6. **Perform Privilege Escalation Testing:** Test profile update functionality to identify unauthorized modifications of sensitive account attributes.

## 10. Key Learning Outcomes

Through this practical exercise, I learned:

- How to inspect profile update requests using Burp Suite.
- How to use Burp Repeater for HTTP request manipulation.
- How to identify sensitive user attributes such as role IDs.
- How parameter manipulation can lead to privilege escalation.
- How vertical privilege escalation occurs in web applications.
- Why sensitive profile attributes must be protected through server-side authorization.

## 11. Conclusion

Successfully exploited a Broken Access Control vulnerability by manipulating the role ID parameter in the user profile update request.

By changing the role ID to `2` and submitting the modified request through Burp Repeater, I was able to escalate my privileges from a normal authenticated user to an administrator.

I subsequently accessed the `/admin` panel and deleted the target user `carlos`, successfully completing the lab.

This exercise demonstrated how insecure handling of privileged user attributes can lead to unauthorized privilege escalation.

**Final Result: Successfully Solved.**

---

## References

- [PortSwigger Web Security Academy – Access Control](https://portswigger.net/web-security/access-control)
- [OWASP Top 10 – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [CWE-269 – Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html)
- [CWE-862 – Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)

**Practice Area:** Web Application Penetration Testing

**Category:** Access Control

**Difficulty:** Apprentice
