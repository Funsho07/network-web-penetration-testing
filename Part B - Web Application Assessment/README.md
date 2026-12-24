# Part B – Web Application Security Assessment

## Project Overview

This project documents a hands-on security assessment of the TCM Specialty Coffee Review web application, conducted in an isolated VirtualBox laboratory environment.

Burp Suite Community Edition was used to intercept and inspect HTTP requests and responses, while controlled manual testing was performed to evaluate application behaviour and identify security weaknesses.

**Target application:** TCM Specialty Coffee Review  
**Application URL:** `http://localhost/capstone/index.php`

## Assessment Environment and Tools

- VirtualBox laboratory environment
- TCM Specialty Coffee Review application
- Burp Suite Community Edition
- Chromium (Burp embedded browser)

## 1. Application Mapping

The initial assessment examined the application homepage, coffee catalogue, individual product pages, login and registration interfaces.

### Unauthenticated homepage

![Unauthenticated homepage](B01-unauthenticated-homepage.png)

### Coffee product details

![Huan coffee product details](B02-product-detail-huan.png)

### Login and registration interfaces

![Login form](B04-login-form.png)

![Registration form](B05-registration-form.png)

## 2. HTTP Traffic Analysis with Burp Suite

Burp Suite was used to capture application traffic and inspect requests and responses generated during normal application navigation and authentication.

### Initial HTTP history

![Initial Burp HTTP history](B07-burp-initial-http-history.png)

### Unfiltered HTTP history

![Unfiltered Burp HTTP history](B08-burp-http-history-unfiltered.png)

### Product detail request and response

![Product detail request and response](B09-burp-product-detail-request-response.png)

### Authentication request

![Authentication POST request](B11-authentication-post-request.png)

The login request was submitted to `/capstone/auth.php` and returned an HTTP 302 redirect following successful authentication.

## 3. Authentication and Access Control

The application provides guest and authenticated-user functionality.

| Functionality | Guest | Authenticated user |
|---|---|---|
| View homepage | Allowed | Allowed |
| View coffee details | Allowed | Allowed |
| Submit a rating | Login required | Available |
| Logout | Not applicable | Available |

### Authenticated homepage

![Authenticated homepage](B06-authenticated-homepage.png)

### Guest rating restriction

When a guest attempted to submit a rating, the application displayed a login-required message.

![Guest rating restriction](B03-rating-login-required.png)

The tested interface did not expose a separate administrator role.

## 4. Stored HTML Injection

An authenticated user submitted a controlled comment containing HTML markup through the coffee rating feature.

The submitted markup was subsequently displayed in the customer comments section. Inspection of the HTTP response showed that the HTML elements were returned without appropriate encoding.

![Stored HTML injection evidence](B12-stored-html-injection-burp-response.png)

**Assessment result:** Stored HTML injection confirmed. JavaScript execution through the stored comment was not demonstrated; therefore, stored XSS was not confirmed.

**Recommendation:** Apply context-aware output encoding and safely handle user-submitted comments before displaying them.

## 5. Database Input Handling and SQL Injection Testing

The `coffee` query parameter was assessed using invalid identifiers and controlled SQL-style inputs.

### Invalid coffee identifier

An invalid numeric identifier resulted in the application displaying a controlled "No coffee found" message.

![Invalid coffee identifier handling](B13-invalid-coffee-id-handling.png)

Additional tests included a single quote, Boolean true and false conditions, and an OR-based expression.

The Boolean conditions returned the same Huan product response, while the OR-based request returned HTTP 400 Bad Request.

**Assessment result:** SQL injection was not confirmed. The observed results were inconclusive and do not establish that the parameter is vulnerable or fully protected.

**Recommendation:** Review database query construction and use parameterised queries. Further validation should be performed through source-code review and controlled retesting.

## 6. Password Policy and Registration Validation

Registration testing identified weaknesses in password validation.

A short password was accepted during testing. Password confirmation validation was also assessed.

![Registration test result](B14-weak-password-registration-success.png)

**Assessment result:** Weak password policy and password confirmation validation weaknesses were observed during testing.

**Recommendations:**
- Enforce a suitable minimum password length.
- Apply appropriate password-strength requirements.
- Verify that password and confirmation values match before creating an account.
- Store passwords using a secure password-hashing algorithm.

## 7. Reflected HTML Injection and Cross-Site Scripting

The homepage `message` parameter was tested with controlled input.

The application reflected supplied content in its notification area.

### Reflected HTML injection

![Reflected HTML injection response](B16-reflected-html-injection-burp-response.png)

### Confirmed reflected XSS

A controlled JavaScript proof-of-execution test was performed using the same parameter. The browser executed the supplied JavaScript and displayed an alert containing the test marker.

![Reflected XSS proof of execution](B17-confirmed-reflected-xss-alert.png)

**Assessment result:** Reflected Cross-Site Scripting (XSS) confirmed.

**Recommendation:** Apply context-appropriate output encoding to untrusted input and avoid inserting user-controlled content into executable HTML or JavaScript contexts.

## 8. Session Cookie Security

Inspection of the initial session cookie response showed:

`Set-Cookie: PHPSESSID=[redacted]; path=/`

The cookie did not explicitly include the `HttpOnly`, `Secure` or `SameSite` attributes.

**Assessment result:** Session-cookie hardening weakness observed.

**Recommendations:**
- Set `HttpOnly` to prevent client-side scripts from reading the session cookie.
- Set `Secure` when the application is served over HTTPS.
- Configure an appropriate `SameSite` policy.
- Review session lifecycle and session ID regeneration after authentication.

## 9. File Upload Assessment

The application interface and tested product functionality were reviewed for file-upload features.

No file-upload functionality was identified within the assessed interface.

**Assessment result:** No upload functionality observed within the tested application interface.

## 10. Summary of Findings

| Security area | Result |
|---|---|
| Reflected XSS | Confirmed |
| Stored HTML injection | Confirmed |
| Stored XSS | Not confirmed |
| Password policy | Weakness observed |
| Password confirmation | Validation weakness observed |
| Session cookie attributes | Hardening weakness observed |
| SQL injection | Not confirmed |
| File upload | No functionality identified |

## 11. Remediation Priorities

1. Remediate reflected XSS through context-aware output encoding.
2. Encode or sanitise stored comments before rendering them.
3. Enforce stronger password requirements and password confirmation checks.
4. Configure appropriate session-cookie security attributes.
5. Review database queries and use parameterised statements.
6. Retest confirmed findings after remediation.

## 12. Full Assessment Reports

The detailed Part B assessment reports provide the methodology, technical observations, evidence, remediation recommendations and retesting guidance.

- **Word report:** `Part_B_Web_Application_Assessment.docx`
- **PDF report:** `Part_B_Web_Application_Assessment.pdf`

## Disclaimer

All testing was conducted within an isolated laboratory environment for educational and cybersecurity assessment purposes. Findings reflect the behaviour observed during the documented tests and should not be interpreted as a complete security audit of the application.
