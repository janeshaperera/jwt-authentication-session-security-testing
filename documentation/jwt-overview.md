# JWT Authentication & Session Management Overview

> **Note:** This document provides general technical background on JSON Web Tokens (JWTs) and session management to support the testing activities documented in this repository. It does not represent project-specific test results. For actual testing steps and observations, see [Testing Methodology](./testing-methodology.md) and [Security Findings](./security-findings.md).

## 1. What Is JWT Authentication?

A **JSON Web Token (JWT)** is an open, compact, URL-safe standard (RFC 7519) used to represent claims securely between two parties. In web applications and APIs, JWTs are commonly used for **authentication** and **authorization**:

1. A user submits login credentials (such as an email and password) to an authentication endpoint over HTTP/HTTPS.
2. If the credentials are valid, the server generates a signed JWT containing user identity and session metadata (claims) and returns it to the client.
3. On subsequent requests to protected endpoints, the client includes the JWT—typically in the `Authorization: Bearer <token>` HTTP header or in a cookie.
4. The server verifies the token's cryptographic signature and checks relevant claims (such as expiration) before granting access to the requested resource.

## 2. JWT Structure

A compact JWT consists of three Base64URL-encoded JSON parts separated by dots (`.`):

```text
<Header>.<Payload>.<Signature>
```

### 2.1 Header

The **Header** typically identifies the token type (`typ`) and the signing algorithm (`alg`), such as HMAC-SHA256 (`HS256`) or RSA-SHA256 (`RS256`).

*Illustrative example (not a real token):*

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### 2.2 Payload

The **Payload** contains **claims**—statements about the user and additional metadata. Common registered claims include:

- `sub` (Subject): Identifier for the authenticated user.
- `iat` (Issued At): Unix timestamp indicating when the token was issued.
- `exp` (Expiration Time): Unix timestamp after which the token should no longer be accepted.
- `iss` (Issuer): Entity that issued the token.

Applications may also include custom claims (such as user roles or email addresses). Because the payload is Base64URL-encoded—**not encrypted**—anyone who intercepts or inspects a standard JWT (JWS) can decode and read its claims. Sensitive data such as passwords or secrets should never be placed in a JWT payload.

*Illustrative example (not a real token):*

```json
{
  "sub": "example-user-id",
  "role": "customer",
  "iat": 1700000000,
  "exp": 1700003600
}
```

### 2.3 Signature

The **Signature** is created by signing the encoded Header and Payload with a secret key (for symmetric algorithms like `HS256`) or a private key (for asymmetric algorithms like `RS256`):

```text
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

The signature ensures **integrity**: if any character in the Header or Payload is altered, signature verification fails on the server (assuming proper verification is implemented).

## 3. Authentication vs. Session Management

### Stateful Sessions

In traditional server-side session management:

- The server creates a session record in memory or a database and returns an opaque session ID (often in a cookie).
- Logging out deletes or invalidates that session record on the server, immediately ending access for that session ID.

### Stateless JWT Sessions

In purely stateless JWT implementations:

- The server does not store active session records; it validates incoming tokens using only the signature and claims (such as `exp`).
- Because no server-side state is tracked, **clicking "Logout" in the client application may only delete the token from browser storage** (such as `localStorage`, `sessionStorage`, or cookies).
- Unless the server implements a revocation mechanism (such as a token blocklist, short-lived access tokens paired with revocable refresh tokens, or session versioning), a previously issued JWT can remain cryptographically valid until its `exp` timestamp expires.

This architectural difference is why **post-logout token validity testing** is an important part of web application and API security assessments.
