# Web Application Vulnerability Analysis using DVWA, WebGoat and Burp Suite

## Overview

This practical lab investigates common web application vulnerabilities using intentionally vulnerable applications and **Burp Suite** for HTTP request analysis and manipulation.

The experiment covers:

- SQL Injection (SQLi)
- Reflected Cross-Site Scripting (XSS)
- Stored Cross-Site Scripting (XSS)
- Insecure Direct Object Reference (IDOR)

> **Disclaimer:** All testing was performed on intentionally vulnerable applications in an authorized local lab environment for educational purposes.

---

## Objective

To practically identify and demonstrate **SQL Injection, Cross-Site Scripting, and IDOR vulnerabilities**, while understanding their behavior at the HTTP request/response level using Burp Suite.

---

## Tools & Environment

| Tool | Purpose |
|---|---|
| **DVWA** | SQL Injection and XSS testing |
| **OWASP WebGoat** | IDOR / Broken Access Control testing |
| **Burp Suite Community Edition** | HTTP interception and request manipulation |
| **Burp Proxy** | Capture HTTP requests and responses |
| **Burp Repeater** | Modify and replay HTTP requests |
| **Docker** | Host vulnerable applications locally |
| **Browser** | Interact with the applications |

DVWA was configured at the **Low Security Level** for the vulnerability demonstrations.

---

# 1. SQL Injection

## Aim

To demonstrate how insufficient handling of user-controlled input can allow modification of the logical structure of a backend SQL query.

## Methodology

The **SQL Injection** module in DVWA was selected.

Normal user IDs were initially submitted to observe the expected application behavior.

```text
1
2
3
```

Each value returned the corresponding database record.

A quotation mark was then introduced into the input.

```text
1'
```

The resulting database error indicated that user-controlled input was likely being incorporated into a dynamically constructed SQL statement.

A basic tautology was then tested:

```sql
1' OR '1'='1' #
```

Since the condition `'1'='1'` is always true, multiple database records were returned.

This demonstrated that the supplied input was capable of altering the intended SQL query logic.

---

## Burp Suite Analysis

DVWA traffic was routed through **Burp Suite Proxy**.

The SQL Injection request was identified in:

```text
Proxy → HTTP History
```

The request contained a client-controlled `id` parameter.

Example:

```http
GET /vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1
```

The request was then:

```text
Intercepted Request
        ↓
Send to Repeater
        ↓
Modify ID / SQL parameter
        ↓
Send Request
        ↓
Observe Response
```

Changing the ID parameter produced different database records, confirming that the client-controlled value directly influenced the server-side operation.

---

## Finding

**SQL Injection was confirmed.**

The application failed to adequately separate user-controlled data from SQL syntax, allowing modification of the logical structure of the database query.

---

## Mitigation

- Use **parameterized queries / prepared statements**
- Avoid SQL query construction through string concatenation
- Perform server-side input validation
- Apply least-privilege database permissions
- Avoid exposing detailed SQL/database errors

---

# 2. Reflected Cross-Site Scripting (XSS)

## Aim

To determine whether user-controlled input is returned to the browser without appropriate output encoding.

## Methodology

Normal input was first supplied:

```text
Neha
```

The application returned:

```text
Hello Neha!
```

HTML markup was then supplied:

```html
<b>TEST</b>
```

The browser interpreted the HTML instead of displaying the tags as plain text.

This suggested that user-controlled content was being inserted into the HTML response without proper encoding.

A harmless JavaScript proof-of-concept was subsequently tested:

```html
<script>alert('XSS')</script>
```

The browser executed the JavaScript and displayed an alert.

---

## Burp Suite Analysis

The corresponding request was captured using:

```text
Burp Suite
    ↓
Proxy
    ↓
HTTP History
    ↓
Send to Repeater
```

The vulnerable input parameter was modified directly inside **Burp Repeater**.

The response demonstrated that the supplied content was being returned inside the generated HTML.

---

## Finding

**Reflected XSS was confirmed.**

User-controlled content was reflected into the application's response without appropriate output encoding and was interpreted by the browser as executable JavaScript.

---

## Mitigation

- Apply context-aware output encoding
- Validate user-controlled input
- Use framework-provided escaping mechanisms
- Implement a suitable **Content Security Policy (CSP)**
- Avoid directly inserting untrusted input into executable HTML contexts

---

# 3. Stored Cross-Site Scripting

## Aim

To demonstrate how unsanitized persistent user content can be stored by an application and execute whenever the stored content is subsequently displayed.

## Methodology

The **Stored XSS** module in DVWA was opened.

Normal guestbook data was initially submitted to verify that the application stored the supplied information.

A harmless JavaScript proof-of-concept was then entered into the vulnerable field:

```html
<script>alert('Stored XSS')</script>
```

Unlike reflected XSS, the supplied input was stored by the application.

When the affected page was subsequently loaded, the stored content was rendered by the browser and the JavaScript executed.

---

## Finding

**Stored XSS was confirmed.**

The application stored untrusted user-controlled content and subsequently rendered it without sufficient output encoding.

The key difference from reflected XSS is that the payload **persists within the application** and may execute during later page visits.

---

## Mitigation

- Apply contextual output encoding when rendering stored content
- Validate and sanitize user input where appropriate
- Use secure templating mechanisms with automatic escaping
- Implement CSP as an additional defense layer

---

# 4. Insecure Direct Object Reference (IDOR)

## Aim

To investigate whether an authenticated user can access an object belonging to another user simply by manipulating an object identifier.

---

## Environment

Standard DVWA does not provide a dedicated IDOR module.

Therefore, **OWASP WebGoat** was used as the intentionally vulnerable environment for the IDOR investigation.

WebGoat was launched locally using Docker:

```bash
sudo docker run -p 8081:8080 -p 9090:9090 webgoat/webgoat
```

The application was accessed locally and a temporary lab account was created.

The IDOR lesson was selected through:

```text
Broken Access Control
        ↓
Insecure Direct Object Reference
```

---

## IDOR Reconnaissance

WebGoat traffic was routed through Burp Suite.

The following profile request was identified in **HTTP History**:

```http
GET /WebGoat/IDOR/profile HTTP/1.1
```

The JSON response contained profile information including an internal:

```text
userId
```

The `userId` was therefore identified as a potential **direct object reference**.

However, exposing an identifier alone does **not** prove IDOR.

The next step is to determine whether the identifier can be manipulated to access an object that the authenticated user is not authorized to access.

---

## IDOR Authorization Testing

The legitimate request is first established as the baseline.

```text
Authenticated User
        ↓
Request Own Profile
        ↓
Record Baseline Response
        ↓
Identify Object ID
        ↓
Modify Object ID
        ↓
Send Modified Request
        ↓
Compare Response
```

The request is sent to **Burp Repeater**, where only the object identifier is modified while the same authenticated session is maintained.

Conceptually:

```http
GET /profile/101
```

may represent the authenticated user's object.

The identifier can then be changed:

```http
GET /profile/102
```

The server response is examined.

If another user's resource is returned without an appropriate authorization failure, the application suffers from **IDOR / Broken Object-Level Authorization**.

---

## Authentication vs Authorization

The experiment highlights an important distinction:

```text
Authentication
      ↓
"Who are you?"

Authorization
      ↓
"Are you allowed to access THIS resource?"
```

An application may correctly authenticate a user while still failing to verify whether that user is authorized to access a particular object.

---

## IDOR Impact

Successful exploitation of an IDOR vulnerability may result in:

- Unauthorized disclosure of another user's information
- Horizontal privilege escalation
- Unauthorized modification of resources
- Unauthorized deletion of resources
- Exposure of sensitive application objects

---

## IDOR Mitigation

- Perform server-side authorization checks for **every object request**
- Verify object ownership before returning data
- Apply deny-by-default access-control policies
- Never rely on hidden or difficult-to-guess IDs as an authorization mechanism
- Log and monitor suspicious object-access attempts

---

# Burp Suite Workflow

A common workflow was followed throughout the experiment:

```text
Browser
   ↓
Burp Proxy
   ↓
HTTP History
   ↓
Identify Request
   ↓
Send to Repeater
   ↓
Modify Parameter
   ↓
Resend Request
   ↓
Compare Response
```

## Burp Proxy

Used to intercept HTTP communication between the browser and vulnerable application.

## HTTP History

Used to examine:

- HTTP methods
- Endpoints
- Parameters
- Cookies
- Session identifiers
- Request bodies
- HTTP status codes
- Server responses

## Burp Repeater

Used to manually modify and resend individual requests.

This made it possible to determine how changes to client-controlled parameters affected server-side behavior.

---

# Results Summary

| Vulnerability | Application | Key Observation |
|---|---|---|
| **SQL Injection** | DVWA | User input altered backend SQL query logic |
| **Reflected XSS** | DVWA | Reflected input was interpreted as executable browser content |
| **Stored XSS** | DVWA | Stored user input executed when subsequently rendered |
| **IDOR** | WebGoat | Direct object references were identified and object-level authorization was investigated |

---

# Key Learning Outcomes

Through this experiment, I gained practical experience in:

- Configuring and using **Burp Suite Proxy**
- Inspecting requests through **HTTP History**
- Modifying and replaying requests using **Burp Repeater**
- Identifying client-controlled HTTP parameters
- Understanding the basic working of SQL Injection
- Distinguishing **Reflected XSS** from **Stored XSS**
- Understanding IDOR as an **authorization vulnerability**
- Differentiating **authentication from authorization**
- Analyzing vulnerabilities at the HTTP request/response level
- Understanding basic remediation techniques for common web vulnerabilities

---

# Conclusion

This experiment provided practical exposure to three major classes of web application security vulnerabilities: **Injection, Cross-Site Scripting, and Broken Access Control**.

**SQL Injection** demonstrated how unsafe handling of user-controlled input can alter backend database queries.

**Reflected and Stored XSS** demonstrated how improper handling and encoding of untrusted content can cause browser-side JavaScript execution.

**IDOR testing** demonstrated why successful authentication alone is insufficient and why applications must enforce object-level authorization for every requested resource.

Burp Suite provided visibility into the underlying HTTP communication and enabled requests to be systematically **captured, inspected, modified, replayed, and compared**.

The central security principle demonstrated throughout the experiment was:

> **Never trust client-controlled input or client-supplied object references. Input handling and authorization must be securely enforced on the server side.**

---

## Ethical Notice

This repository documents cybersecurity exercises conducted exclusively against **intentionally vulnerable applications in an authorized local lab environment**.

The techniques documented here should only be used on systems that you own or have explicit permission to test.
