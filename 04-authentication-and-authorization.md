# Authentication & Authorization

## Authentication

Authentication verifies a user's identity.

Typical login flow:
1. The user enters an email address and password.
2. The frontend sends the credentials to the backend over a secure connection.
3. The backend validates the input and retrieves the user record.
4. The backend verifies the password.
5. If the credentials are valid, the server establishes a session or issues a token for subsequent requests.

**HTTP status code:** `401 Unauthorized` indicates that valid authentication credentials are missing or invalid.

## Authorization

Authorization determines what an authenticated user is allowed to access or do.

**HTTP status code:** `403 Forbidden` indicates that the server understood the request but refuses to authorize it.

## Session Management

A session stores server-side information about an authenticated user's activity.

Typical flow:
1. The server creates a session and stores its data.
2. The browser receives a session identifier, usually in a cookie.
3. The browser sends the cookie with subsequent requests.
4. The server uses the session ID to retrieve the associated session data.

Session data can be stored in a database or a fast in-memory store such as Redis. Sessions usually expire after a defined period or when explicitly invalidated.

### Session-Based Authentication

The server authenticates requests by looking up the session associated with the session ID sent by the client.

## JSON Web Token (JWT)

JWT is a compact token format used to securely transmit claims between parties. In authentication systems, the server can issue a JWT after a successful login, and the client sends it with subsequent requests.

Example:

```http
GET /api/orders
Authorization: Bearer <token>
```

**Bearer** means that possession of the token is sufficient to use it. Therefore, bearer tokens must be protected from theft.

### JWT Structure

A JWT has three parts:
1. **Header:** Specifies the token type and signing algorithm.
2. **Payload:** Contains claims, such as user ID, role, and expiration time.
3. **Signature:** Allows the recipient to verify that the token has not been altered and was signed by a trusted party.

Example payload:

```json
{
  "userId": 123,
  "role": "admin",
  "iat": 1790000000,
  "exp": 1790003600
}
```

### Session vs. JWT

| Session-Based | JWT-Based |
|---|---|
| Session data is stored on the server. | Claims needed for validation are carried in the token. |
| Usually uses a session ID. | Uses an access token. |
| Server-side invalidation is straightforward. | Immediate invalidation may require additional mechanisms. |
| Usually requires a session store. | Signed tokens can often be validated without querying a session store. |
| Stateful on the server. | Commonly stateless when used without server-side token state. |

**Security notes:**
- A typical signed JWT is not encrypted. Its header and payload are Base64URL-encoded, so they can be read. Do not put passwords or other sensitive data in the payload.
- Storing tokens in `localStorage` exposes them to theft through successful XSS attacks.
- `HttpOnly` and `Secure` cookies can reduce token exposure to JavaScript. When cookies are used for authentication, CSRF protections must also be considered.

## Access Tokens and Refresh Tokens

- **Access Token:** Sent to access protected APIs. It usually has a relatively short lifetime.
- **Refresh Token:** Used to obtain a new access token. It usually has a longer lifetime and must be stored and protected carefully.

## OAuth 2.0

OAuth 2.0 is an authorization framework that allows an application to access specific resources on behalf of a user without receiving the user's password.

This is called **delegated authorization**.

### Authorization Code Flow

Example: An application requests access to a user's Google Calendar.

1. The user selects **Connect Google**.
2. The application redirects the user to Google's authorization server.
3. The user reviews and approves the requested permissions.
4. Google redirects the user back with an authorization code.
5. The backend exchanges the code for tokens.
6. The application uses the access token to access the approved resources.

## OpenID Connect (OIDC)

OpenID Connect is an identity layer built on top of OAuth 2.0. It enables applications to authenticate users through an identity provider.

Example: **Sign in with Google**.

After the user authenticates, the identity provider issues an ID token. The application validates the token and uses the verified identity information to sign the user in.

**Key distinction:** OAuth 2.0 is primarily for authorization; OIDC adds standardized user authentication.

## Role-Based Access Control (RBAC)

RBAC assigns permissions to roles, then assigns roles to users.

Instead of defining permissions separately for every user, the system defines:
- Users.
- Roles.
- Permissions.

For example, an `admin` role may have permission to manage users, while a `customer` role may only manage their own account.

## Attribute-Based Access Control (ABAC)

ABAC makes access decisions based on attributes of the user, resource, action, or environment.

Examples:
- A user can view only their own orders (ownership).
- An employee can access a resource only during working hours (time).
