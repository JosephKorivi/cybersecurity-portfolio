# SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

## 1. Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | SQL Injection |
| Difficulty | Apprentice |
| Status | Solved |
| Vulnerability | SQL Injection |
| Target functionality | Product category filter |

## 2. Objective

Exploit the SQL injection vulnerability in the product category filter to retrieve one or more unreleased products.

## 3. Vulnerability Overview

SQL Injection occurs when an application incorporates untrusted user input into SQL queries without safely handling that input.

In this lab, the application uses a SQL query similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

The `category` value is controlled by the user's selection.

The vulnerability allows manipulation of the SQL query's logic, potentially bypassing the restriction that limits results to released products.

## 4. Lab Environment

- Platform: PortSwigger Web Security Academy
- Application: Deliberately vulnerable training application
- Tool: Burp Suite
- Functionality tested: Product category filtering

## 5. Testing Methodology

The lab focuses on identifying and testing SQL injection through the product category filter.

The investigation involves:

1. Observing the product category filtering functionality.
2. Intercepting and examining the relevant HTTP request.
3. Identifying the category parameter.
4. Testing whether the parameter influences SQL query behavior.
5. Validating whether unreleased products can be retrieved.

## 6. Practical Execution

**Observed SQL query:**

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

**Testing details:**

- Parameter tested: To be added from your Burp Suite evidence.
- Payload used: To be added from your actual lab execution.
- HTTP response: To be documented.
- Final observation: The lab was successfully solved.

## 7. Security Impact

An attacker may manipulate application queries to retrieve records that should not be accessible through the normal application interface.

Depending on the application's implementation and database permissions, this may expose hidden, unreleased, or otherwise restricted information.

## 8. Recommended Remediation

- Use parameterized queries or prepared statements.
- Avoid constructing SQL queries through unsafe string concatenation.
- Validate input according to expected application behavior.
- Apply least-privilege permissions to database accounts.
- Avoid relying on client-side filtering for access restrictions.

## 9. Key Learnings

- Understand how user-controlled parameters can influence SQL queries.
- Identify SQL injection opportunities in filtering functionality.
- Understand how query conditions can restrict database results.
- Recognize the importance of parameterized queries.

## 10. Evidence

Add sanitized screenshots of:

- Product category filtering.
- Burp Suite request analysis.
- Successful retrieval of unreleased products.
- PortSwigger lab solved confirmation.

## 11. References

- https://portswigger.net/web-security/sql-injection
- https://owasp.org/www-community/attacks/SQL_Injection
