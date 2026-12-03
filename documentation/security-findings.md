# Security Findings & Observations

> **Important:** This document strictly separates **Confirmed Findings**, **Observations from Actual Testing Activities**, and **General Security Recommendations**. No vulnerabilities, exploit outcomes, HTTP status codes, or server responses have been fabricated. Any specific response details or screenshots from the local test run should be added only after verifying the original Burp Suite captures.

## 1. Summary of Testing Activities

| Activity | Status | Evidence Status |
| :--- | :--- | :--- |
| Capture HTTP requests via Burp Suite Proxy | Completed | Provided (sanitized): [01-burp-proxy.png](../screenshots/01-burp-proxy.png) |
| Identify login API endpoint (`POST /rest/user/login`) | Completed | Provided (sanitized): [01-burp-proxy.png](../screenshots/01-burp-proxy.png) |
| Inspect JWT structure and claims (`jwt.io`) | Completed | Provided (sanitized): [02-jwt-analysis.png](../screenshots/02-jwt-analysis.png) |
| Resend authenticated requests via Burp Repeater | Not Verified — Evidence Not Available | No screenshot available |
| Test previously issued JWT acceptance after logout | Not Verified — Evidence Not Available | No screenshot available |
| Analyse server responses for session behaviour | Not Verified — Evidence Not Available | No Repeater response evidence available |

## 2. Confirmed Findings

- **Exposure of Password Hash in JWT Payload (Observed in `02-jwt-analysis.png`):**
  - **Status:** Confirmed via screenshot inspection
  - **Observed Behaviour:** The decoded JWT payload contains a `data` object that includes a `password` hash alongside user metadata (`id`, `email`, `role: "customer"`, `isActive`, timestamps).
  - **Security Note:** Standard JWT payloads are Base64URL-encoded rather than encrypted, meaning any party that holds the token can decode and read its claims. Sensitive fields such as password hashes should not be included in JWT payloads.
- **Post-Logout JWT Acceptance:**
  - **Status:** **Not Verified — Evidence Not Available.** No Burp Repeater or post-logout replay screenshots are available to confirm whether previously issued JWTs remained accepted after logout.

## 3. Observations

During the hands-on lab session against a local OWASP Juice Shop container:

- **Login & Token Issuance (`01-burp-proxy.png`):** Authentication traffic was intercepted through Burp Proxy. `POST /rest/user/login` returned `HTTP/1.1 200 OK` with a JSON response containing `authentication.token` (a JWT), `bid`, and `umail`.
- **JWT Structure & Claims (`02-jwt-analysis.png`):** Inspecting the issued JWT in `jwt.io` showed Header `{"typ": "JWT", "alg": "RS256"}` and a Payload containing a `data` object (including `id`, `email`, a `password` hash, `role: "customer"`, `isActive`, and timestamps), plus `bid` and `iat`. Placing a password hash inside a Base64URL-encoded JWT payload exposes unnecessary account data to any party holding the token.
- **Request Replay & Post-Logout Behaviour:** **Not Verified — Evidence Not Available.** No Burp Repeater screenshots are currently available to verify pre-logout vs. post-logout HTTP status codes and server responses.

## 4. Security Recommendations

*(General industry best practices relevant to JWT authentication and session management)*

1. **Enforce Server-Side Token Revocation on Logout:**
   If immediate session termination is required on logout, maintain a server-side token revocation list (blocklist), rotate a per-user session version claim, or pair short-lived access tokens with revocable server-side refresh tokens.
2. **Use Short Access Token Lifetimes:**
   Keep JWT `exp` (expiration) windows short to limit the window of exposure if a token is intercepted or reused after logout.
3. **Avoid Sensitive Data in JWT Payloads:**
   Treat JWT payloads as readable by any party that holds the token. Do not store passwords, secrets, or unnecessary personal data in claims.
4. **Validate Algorithms and Signatures Strictly:**
   Explicitly enforce expected signing algorithms on the server and verify signatures, `exp`, `iss`, and `aud` claims on every protected request.
5. **Transmit Tokens Securely:**
   Always serve authentication endpoints and authenticated API requests over HTTPS (TLS) and, when using cookies, set `HttpOnly`, `Secure`, and appropriate `SameSite` attributes.
