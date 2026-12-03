# Testing Methodology

This document describes the testing workflow followed during this project, clearly separating the **actual testing activities performed** from **general tool and concept explanations**.

## 1. Scope & Environment

- **Target Application:** OWASP Juice Shop (intentionally vulnerable web application for security training)
- **Runtime Environment:** Local containerised instance managed via Docker Desktop
- **Testing Tool:** Burp Suite Community Edition
- **Protocols & Formats:** HTTP / HTTPS, JSON Web Tokens (JWT)

All testing was conducted locally in an isolated lab environment.

## 2. Role of Burp Suite Tools Used

*(General tool explanation)*

- **Burp Proxy:** Acts as an intercepting HTTP/HTTPS proxy between the browser and the target application. It allows the tester to observe, capture, and inspect every request and response—including API calls, headers, cookies, and authentication tokens—in real time.
- **Burp Repeater:** Allows the tester to take a captured HTTP request, modify headers, parameters, or tokens if needed, and manually resend the request to the server as many times as needed to observe how the server responds under different conditions.

## 3. Actual Testing Activities Performed

The following six activities represent the actual hands-on work performed in this project:

### Step 1: Capture HTTP Traffic with Burp Suite Proxy
- Configured the browser to route local web traffic through **Burp Suite Proxy**.
- Navigated through the OWASP Juice Shop application and performed a login action while capturing HTTP requests and responses in Proxy History.

### Step 2: Identify the Login API Endpoint
- Reviewed the captured HTTP history in Burp Proxy to locate the authentication request responsible for signing in.
- Identified `POST /rest/user/login` returning `HTTP/1.1 200 OK` with a JSON body containing an `authentication` object (`token`, `bid`, and `umail`).
- Evidence: [01-burp-proxy.png](../screenshots/01-burp-proxy.png) (credentials and token redacted).

### Step 3: Inspect JWT Structure and Claims
- Extracted the issued JWT from the authentication flow and inspected it in the `jwt.io` JWT Debugger.
- Examined the decoded **Header** (`"typ": "JWT"`, `"alg": "RS256"`) and **Payload** claims (including a `data` object with `id`, `email`, `password` hash, `role: "customer"`, `isActive`, timestamps, plus `bid` and `iat`).
- Evidence: [02-jwt-analysis.png](../screenshots/02-jwt-analysis.png) (token, email, and password hash redacted).

### Step 4: Replay Authenticated Requests Using Burp Suite Repeater
- Sent an authenticated API request (carrying the captured JWT) from Burp Proxy to **Burp Repeater**.
- Manually re-issued the authenticated request in Repeater to establish a baseline of how the server responds to a valid, active token.

### Step 5: Logout & Post-Logout Token Validity Testing
- Performed a logout action in the application to end the user session from the client perspective.
- Returned to **Burp Repeater** and manually resent the previously captured authenticated request containing the **pre-logout JWT**.
- Checked whether the server still accepted the previously issued JWT or rejected it after logout.

### Step 6: Analyse Server Responses
- Compared server responses (status codes, headers, and response behaviour) before and after logout.
- Evaluated what the observed behaviour indicates about how the application manages authentication state, token acceptance, and session termination.

## 4. Evidence & Reproducibility

Sanitized screenshots for the Burp Proxy login capture ([01-burp-proxy.png](../screenshots/01-burp-proxy.png)) and JWT structure inspection ([02-jwt-analysis.png](../screenshots/02-jwt-analysis.png)) are stored in `screenshots/`. Burp Repeater request replay and post-logout token validity testing are **Not Verified — Evidence Not Available** because supporting screenshots have not been provided. See [Security Findings](./security-findings.md) for verified observations.
