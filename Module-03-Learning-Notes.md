# Module 03 — Web Application Security
## Beginner Learning Notes

## 1. What is a web application?
A web application is software accessed through a web browser. Examples include online learning portals, shopping websites, email services, and banking portals.

Typical components:
- **Client:** browser or mobile application that sends requests.
- **Web server/application:** receives requests, applies business logic, and sends responses.
- **Database:** stores application data.
- **Network:** carries communication between client and server.

## 2. HTTP request and response
HTTP means Hypertext Transfer Protocol. It is a communication protocol used by browsers and web servers.

A request commonly contains:
- Method
- Path or URL
- Headers
- Optional body

A response commonly contains:
- Status code
- Headers
- Optional body

Example request:
```http
GET / HTTP/1.1
Host: example.com
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: text/html
```

### Common HTTP methods
| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data or request an action |
| PUT | Replace a resource |
| PATCH | Update part of a resource |
| DELETE | Request deletion of a resource |

### Common status codes
| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 301/302 | Redirect |
| 400 | Bad request |
| 401 | Authentication required or invalid |
| 403 | Forbidden |
| 404 | Not found |
| 500 | Internal server error |

## 3. HTTPS and TLS
HTTPS is HTTP protected by TLS encryption. TLS helps protect confidentiality and integrity while data travels between client and server, and authenticates the server using its certificate.

Use HTTPS for login pages and all pages handling sensitive data. Avoid sending passwords or session tokens over plain HTTP.

## 4. Cookies
A cookie is a small value stored by the browser and sent with matching requests. Cookies can help a website maintain a login session or store preferences.

Important cookie attributes:
- **Secure:** send the cookie only over HTTPS.
- **HttpOnly:** prevent JavaScript from reading the cookie.
- **SameSite:** helps limit cross-site cookie sending.
- **Path/Domain:** define where the cookie applies.
- **Expires/Max-Age:** control cookie lifetime.

Do not store passwords or sensitive secrets directly in cookies.

## 5. Sessions
A session represents a user's interaction with an application across multiple requests. A common design stores session information on the server and gives the browser a random session identifier in a cookie.

Security practices:
- Generate unpredictable session identifiers.
- Regenerate the session identifier after login or privilege changes.
- Set appropriate cookie attributes.
- Expire sessions after inactivity and provide logout.
- Invalidate the server-side session during logout.

## 6. Authentication vs authorization
- **Authentication:** verifies who the user is. Example: username and password login.
- **Authorization:** determines what an authenticated user is allowed to do. Example: a student can view their own marks but cannot edit another student's marks.

A successful login does not mean the user should have access to every resource.

## 7. Input validation and output encoding
- Validate input on the server, not only in the browser.
- Use allowlists and suitable length/type limits where practical.
- Use parameterized queries for database operations.
- Encode output according to its context (HTML, attribute, JavaScript, URL).
- Do not rely on blocking a few suspicious characters as the only defense.

## 8. OWASP Top 10 overview
The OWASP Top 10 is a widely used awareness list of important web application security risks. The categories below are from the OWASP Top 10 (2021) edition.

1. **Broken Access Control:** users can perform actions or access data outside their permissions.
2. **Cryptographic Failures:** sensitive data is not properly protected.
3. **Injection:** untrusted input is interpreted as commands or queries.
4. **Insecure Design:** security controls are missing from the design.
5. **Security Misconfiguration:** unsafe settings, unnecessary features, or exposed errors.
6. **Vulnerable and Outdated Components:** dependencies contain known weaknesses or are unsupported.
7. **Identification and Authentication Failures:** login or identity controls are weak.
8. **Software and Data Integrity Failures:** software or data updates are not adequately trusted or verified.
9. **Security Logging and Monitoring Failures:** important security events are not logged or detected properly.
10. **Server-Side Request Forgery (SSRF):** a server is tricked into making unintended requests.

Always check the version of the OWASP list required by your course. The list can change between editions.

## 9. Cross-Site Scripting (XSS)
XSS occurs when an application includes untrusted content in a page in a way that allows it to execute as script in another user's browser.

Common types:
- **Stored XSS:** malicious content is saved by the application and later shown to users.
- **Reflected XSS:** input is returned in a response immediately.
- **DOM-based XSS:** unsafe client-side code uses data in a way that changes the page.

Prevention:
- Use context-aware output encoding.
- Prefer safe DOM APIs and avoid unsafe HTML insertion.
- Validate input as appropriate.
- Use Content Security Policy as an additional layer, not as the only fix.

## 10. SQL injection
SQL injection happens when untrusted input is combined with a SQL query in an unsafe way.

Prevention:
- Use parameterized queries or prepared statements.
- Avoid building SQL statements by string concatenation.
- Use least-privilege database accounts.
- Handle errors without exposing database details.

## 11. Broken access control
Examples include a user viewing another user's private record or accessing an administrator function without permission.

Prevention:
- Check authorization on the server for every protected action.
- Verify ownership of each requested object.
- Deny access by default.
- Do not rely only on hiding buttons or links in the user interface.

## 12. Authentication security
Good practices:
- Use a secure password hashing algorithm designed for passwords.
- Apply rate limiting to login and recovery flows.
- Provide safe password reset processes.
- Use multi-factor authentication where appropriate.
- Avoid revealing whether a particular account exists.
- Protect session tokens and invalidate sessions when needed.

## 13. Security misconfiguration
Examples:
- Debug mode enabled in production.
- Default credentials.
- Unnecessary services or features enabled.
- Detailed stack traces shown to users.
- Missing security headers.

Prevention:
- Use secure configuration baselines.
- Remove default accounts and unused components.
- Separate development and production settings.
- Keep software updated.
- Review security headers and error handling.

## 14. Security headers
Headers that can improve security include:
- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy`
- `frame-ancestors` directive in CSP to help prevent unwanted framing

Choose settings based on application requirements and test them before deployment.

## 15. Secure coding checklist
- Validate data on the server.
- Encode output safely.
- Use parameterized database queries.
- Apply authorization checks to every protected request.
- Store passwords using secure password hashing.
- Protect sessions and cookies.
- Use HTTPS.
- Avoid exposing secrets in source code.
- Keep dependencies updated.
- Log security-relevant events without logging passwords or tokens.
- Return safe error messages.
- Review and test security fixes.

## 16. Security testing workflow
**Identify → Test → Fix → Retest → Document**

1. Identify the application and written scope.
2. Understand the expected behavior.
3. Test only in the approved sandbox.
4. Record minimal evidence that demonstrates the issue.
5. Apply a fix.
6. Retest to confirm the issue is resolved.
7. Document impact, evidence, and recommendations.

## 17. Basic glossary
| Term | Meaning |
|---|---|
| Vulnerability | A weakness that could affect security |
| Threat | Something that could cause harm |
| Risk | Likelihood and impact of a threat exploiting a weakness |
| Exploit | A method that takes advantage of a vulnerability |
| Payload | Data used during a test |
| Sandbox | Isolated environment for safe testing |
| Least privilege | Give only the permissions required |
| Patch | Software update that fixes an issue |

## 18. Revision questions
1. What is the difference between HTTP and HTTPS?
2. What is the purpose of a cookie?
3. How is a session different from a cookie?
4. Explain authentication and authorization.
5. What is broken access control?
6. How do parameterized queries help prevent SQL injection?
7. What are the three common types of XSS?
8. Why should testing be performed in an authorized sandbox?
9. What information belongs in a vulnerability report?
10. Why is retesting important after a fix?

## 19. References
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- MDN HTTP overview: https://developer.mozilla.org/en-US/docs/Web/HTTP
