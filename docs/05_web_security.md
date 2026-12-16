# Phase 5: Web Security, SQL Injection, and XSS

Web flaws remain common because apps mix user input, databases, and browsers. Practise only on local practice apps built for learning.

## Safe practice targets

Run one of these locally or inside your isolated lab:

* OWASP Juice Shop
* OWASP WebGoat
* DVWA

Follow the official setup guide for the project you choose. Keep the app bound to localhost or the lab network. Never expose a vulnerable practice app to the internet.

## Web basics checklist

* [ ] I can explain the request and response cycle.
* [ ] I know the difference between GET and POST.
* [ ] I can read status codes such as 200, 301, 403, 404, and 500.
* [ ] I know cookies store session state and must be protected.
* [ ] I can use browser developer tools to inspect requests.
* [ ] I understand HTTPS protects traffic in transit.

Safe local checks:

```bash
curl -I http://127.0.0.1:3000
curl -s http://127.0.0.1:3000 | head
```

Adjust the port to match your local practice app.

## SQL injection in plain language

SQL injection happens when user input is pasted into a database query as code instead of being handled as data. The database then follows attacker shaped logic.

Classic unsafe pattern in concept form:

```text
query = "SELECT * FROM users WHERE name = '" + user_input + "'"
```

Safe pattern in concept form:

```text
query = "SELECT * FROM users WHERE name = ?"
parameters = [user_input]
```

The fix is parameterised queries, also called prepared statements. Input validation helps, but it is not a substitute for parameterisation.

### Lab exercise: SQL injection defense

1. In your practice app, find a search or login lesson designed for SQL injection.
2. Complete the lesson inside the app.
3. Write the unsafe data flow in your notes.
4. Rewrite the flow with a parameterised query.
5. Add defense layers: least privilege database account, generic error messages, and logging of repeated failures.

## XSS in plain language

Cross site scripting, or XSS, happens when untrusted input is shown in a page as active HTML or JavaScript instead of safe text. A victim browser then runs attacker shaped script in the trusted site context.

Unsafe idea in concept form:

```text
page shows raw user_input as HTML
```

Safe idea in concept form:

```text
page encodes user_input for the exact output context before display
```

The fix is context aware output encoding, safe framework defaults, input validation where suitable, and a strong Content Security Policy as a second layer.

### Lab exercise: XSS defense

1. In your practice app, find a reflected or stored XSS lesson.
2. Complete the lesson inside the app.
3. Identify where input entered and where it was displayed.
4. Write the encoding fix for that output context.
5. Note cookie protections: HttpOnly, Secure, and SameSite where appropriate.

## File upload and access control notes

* Validate file type on the server, not only in the browser.
* Store uploads outside the web root where possible.
* Rename uploaded files and serve them with safe content types.
* Check authorisation on every request. Hiding a button is not access control.
* Rate limit login and password reset flows.

## Web defense checklist

* [ ] Parameterised queries for all database access
* [ ] Output encoding for every user controlled value
* [ ] Authentication with strong password storage using a modern password hash
* [ ] Multifactor authentication for sensitive accounts
* [ ] Secure cookie flags and short session lifetimes where suitable
* [ ] Security headers, including a Content Security Policy
* [ ] Generic errors for users and detailed logs for defenders
* [ ] Regular dependency updates and vulnerability scanning

## Exercise

Pick one lesson from your practice app and write a full finding with the report template. Include impact, safe reproduction inside the lab, root cause, fix, and verification steps.

## Defense notes

OWASP guidance is the reference standard for web defense. Start with the OWASP Top 10, then use the OWASP Cheat Sheet Series while building or reviewing code.
