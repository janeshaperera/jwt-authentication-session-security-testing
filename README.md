# JWT Authentication & Session Security Testing

A hands-on web application security testing project focused on inspecting **JSON Web Token (JWT)** authentication flows and evaluating **session management behaviour** using **Burp Suite Community Edition** against a local **OWASP Juice Shop** instance running in **Docker Desktop**.

---

## 1. Project Introduction

Modern web applications and APIs frequently rely on JSON Web Tokens (JWTs) to authenticate users and authorise API requests. While JWTs simplify stateless authentication, improper token lifecycle handling—especially around **logout** and **server-side token invalidation**—can leave sessions active longer than intended.

This project documents a structured, practical security testing exercise conducted in a local lab environment to understand how JWT authentication works in practice and how to test post-logout session behaviour using HTTP intercepting and replay tools.

---

## 2. Project Objectives

- Capture and inspect live authentication HTTP/HTTPS traffic using **Burp Suite Proxy**.
- Identify the application's login API endpoint and observe how tokens are issued.
- Decode and examine JWT structure (**Header**, **Payload**, **Signature**) and standard claims.
- Replay authenticated API requests manually using **Burp Suite Repeater**.
- Test whether previously issued JWTs remain accepted by the server after a user logs out.
- Analyse server responses to understand how authentication and session state are enforced.

---

## 3. Tools and Technologies

| Category | Tool / Technology | Purpose in This Project |
| :--- | :--- | :--- |
| **Security Testing Proxy** | Burp Suite Community Edition | Intercepting HTTP requests (Proxy) and manually replaying requests (Repeater) |
| **Target Application** | OWASP Juice Shop | Intentionally vulnerable web application for safe, legal security testing |
| **Container Runtime** | Docker Desktop | Running OWASP Juice Shop locally in an isolated container |
| **Authentication Standard** | JSON Web Tokens (JWT) | Token format analysed for structure, claims, and post-logout validity |
| **Protocols** | HTTP / HTTPS | Transport layer analysed for headers, endpoints, and server responses |

---

## 4. Project Environment

- **Target:** OWASP Juice Shop (local container)
- **Host / Runtime:** Docker Desktop (local workstation)
- **Proxy:** Burp Suite Community Edition configured between the browser and the local target
- **Scope:** Local lab environment only; no external or production systems were targeted

---

## 5. Testing Methodology

The testing workflow followed six practical steps:

1. **Traffic Capture:** Routed browser traffic through **Burp Suite Proxy** to record HTTP requests and responses.
2. **Endpoint Identification:** Located the login API endpoint (`POST /rest/user/login`) in Proxy HTTP history.
3. **JWT Inspection:** Examined the issued JWT's Header, Payload, and Signature in `jwt.io` to review signing metadata and claims.
4. **Request Replay:** Sent a captured authenticated request to **Burp Suite Repeater** and re-sent it to establish baseline behaviour.
5. **Post-Logout Token Testing:** Logged out of the application and manually replayed the previously issued JWT in Repeater.
6. **Response Analysis:** Analysed server responses to evaluate authentication enforcement and session termination behaviour.

![Burp Proxy HTTP History - Login API Endpoint](screenshots/01-burp-proxy.png)
*Figure 1: Burp Suite Proxy HTTP history capturing `POST /rest/user/login` (`HTTP/1.1 200 OK`) and the issued JWT response (credentials and token redacted).*

For detailed step-by-step documentation, see [Testing Methodology](documentation/testing-methodology.md).

---

## 6. JWT Authentication Overview

A JWT consists of three Base64URL-encoded parts separated by dots (`Header.Payload.Signature`). The **Header** defines the token type and signing algorithm, the **Payload** holds user and session claims (such as `sub`, `iat`, and `exp`), and the **Signature** protects token integrity.

In the captured token inspected during this project, the decoded Header specified `"typ": "JWT"` and `"alg": "RS256"`, while the Payload contained a `data` object (user metadata, `role: "customer"`, and a password hash), along with `bid` and `iat` claims.

![JWT Structure and Claims Inspection](screenshots/02-jwt-analysis.png)
*Figure 2: Inspecting the decoded JWT Header (`RS256`) and Payload claims in `jwt.io` (token, email, and password hash redacted).*

Because JWTs are often used in **stateless** architectures, the server may validate tokens solely by checking the signature and expiration timestamp—without tracking active sessions in a database. For a complete explanation, see [JWT Overview](documentation/jwt-overview.md).

---

## 7. Session Security Testing

A core focus of this project was **logout and token validity testing**:

- After capturing an authenticated request and confirming it works in **Burp Repeater**, the user session was terminated via the application's logout action.
- The **same pre-logout JWT** was then resent manually using Burp Repeater.
- Server responses were analysed to determine whether logout invalidated the token on the server or only cleared it on the client side.

---

## 8. Findings and Observations

> **Evidence Note:** Sanitized screenshots for Burp Proxy login capture ([01-burp-proxy.png](screenshots/01-burp-proxy.png)) and JWT inspection ([02-jwt-analysis.png](screenshots/02-jwt-analysis.png)) are included. Burp Repeater replay and post-logout token testing are **Not Verified — Evidence Not Available** (no supporting screenshots are currently available). No unverified vulnerabilities or Repeater responses have been fabricated.

- **Visibly Observed in Screenshots:**
  - **Login Endpoint & Token Issuance:** `POST /rest/user/login` returned `HTTP/1.1 200 OK` with a JSON body containing an `authentication` object (`token`, `bid`, and `umail`).
  - **JWT Structure & Claims:** The token uses `"typ": "JWT"` and `"alg": "RS256"`. Its decoded payload includes user `data` (`id`, `email`, `password` hash, `role: "customer"`, `isActive`, timestamps), `bid`, and `iat`. Including a password hash inside a Base64URL-encoded JWT payload exposes unnecessary account data to anyone who can read the token.
- **Burp Repeater & Post-Logout Testing:**
  - **Not Verified — Evidence Not Available.** Exact HTTP status codes and server responses from replaying authenticated requests in Burp Repeater before and after logout are not verified because no Repeater screenshots are currently available.

See [Security Findings](documentation/security-findings.md) for the findings and observations record.

---

## 9. Security Recommendations

General best practices for securing JWT-based authentication and sessions include:

- Implement server-side token revocation (such as a blocklist, session versioning, or revocable refresh tokens) if immediate logout invalidation is required.
- Keep access token expiration (`exp`) lifetimes short.
- Never store sensitive data (passwords, secrets) inside JWT payloads, as Base64URL encoding is not encryption.
- Enforce strict signature and claim validation on every protected endpoint.
- Always transmit JWTs over HTTPS and apply secure cookie flags (`HttpOnly`, `Secure`, `SameSite`) when storing tokens in cookies.

---

## 10. Limitations

- **Lab Environment:** Testing was performed against a local, intentionally vulnerable training application (OWASP Juice Shop), not a production system.
- **Tooling Scope:** Testing used Burp Suite Community Edition (manual Proxy and Repeater workflows) rather than automated enterprise scanners.
- **Evidence Scope:** Sanitized screenshots are available for Burp Proxy login capture and JWT inspection; Burp Repeater and post-logout token replay are **Not Verified — Evidence Not Available**.
- **Focused Scope:** This project specifically focused on JWT inspection and post-logout token replay rather than a full-application penetration test.

---

## 11. Repository Structure

```text
jwt-auth-session-security-testing/
├── README.md
├── LICENSE
├── screenshots/
│   ├── 01-burp-proxy.png            # Sanitized Burp Proxy capture of POST /rest/user/login
│   └── 02-jwt-analysis.png          # Sanitized jwt.io inspection of JWT Header & Payload
└── documentation/
    ├── jwt-overview.md              # Technical overview of JWT structure & session management
    ├── testing-methodology.md       # Step-by-step Burp Suite testing workflow
    └── security-findings.md         # Findings, observations, and security recommendations
```

---

## 12. Disclaimer

This project was conducted strictly for **educational and defensive security learning purposes** in a local, self-hosted lab environment using **OWASP Juice Shop**. Do not use these techniques against any system or application without explicit written authorization.
