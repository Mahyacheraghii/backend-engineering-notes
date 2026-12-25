# Security

The goal of application security is to protect user data, prevent unauthorized access, and defend against common attacks.

## Common Attacks

### SQL Injection

SQL Injection occurs when untrusted input is inserted into a SQL query in a way that changes its structure or behavior.

Unsafe example:

```js
const query = `
  SELECT * FROM users
  WHERE username = '${username}'
  AND password = '${password}'
`;
```

Because user input is directly inserted into the query, an attacker may manipulate the SQL statement.

Prevention:
- Use parameterized queries.
- Use prepared statements.
- Use an ORM, such as Prisma, appropriately.
- Never trust user input.

### Cross-Site Scripting (XSS)

XSS occurs when an attacker injects malicious script content into a web page, causing it to execute in another user's browser.

Prevention:
- Escape untrusted output in HTML contexts.
- Use frameworks such as React that escape text by default.
- Avoid `dangerouslySetInnerHTML` unless the content is properly sanitized.
- Validate and sanitize input where appropriate.

### Cross-Site Request Forgery (CSRF)

CSRF tricks an authenticated user's browser into sending an unwanted request to a site where the user is already logged in.

Example:
1. A user logs in to a banking website and receives an active session cookie.
2. The user visits a malicious website.
3. The malicious site causes the browser to send a request to the banking website.
4. The browser may automatically include the authentication cookie.
5. If the banking website lacks appropriate protections, it may process the unwanted request.

Prevention:
- CSRF tokens.
- Appropriate `SameSite` cookie settings.
- Origin and Referer validation where appropriate.

### Cross-Origin Resource Sharing (CORS)

CORS is a browser-enforced mechanism that allows a server to specify which origins may access its resources from browser-based scripts.

An **origin** consists of:
- Protocol.
- Domain (host).
- Port.

Example:
- Frontend: `http://localhost:3000`
- Backend: `http://localhost:5000`

Different ports mean these URLs have different origins.

Browsers enforce the Same-Origin Policy by default. A backend can use CORS response headers to allow selected origins.

**Important:** CORS is a browser security mechanism, not an authentication system. It does not prevent direct API access from tools or clients that do not enforce browser CORS rules.

## HTTPS and TLS

HTTP is a protocol for transferring data between clients and servers.

HTTPS is HTTP protected by TLS (Transport Layer Security).

TLS provides three main security properties:
1. **Confidentiality:** Encryption prevents unauthorized parties from reading transmitted data.
2. **Integrity:** Protects data against undetected modification in transit.
3. **Authentication:** Certificates help verify the server's identity.

## Encryption

Encryption transforms plaintext into ciphertext using an algorithm and key.

| Type | Description | Example |
|---|---|---|
| Symmetric Encryption | Uses the same key for encryption and decryption. | AES |
| Asymmetric Encryption | Uses a public/private key pair. | RSA |

## Hashing

Hashing transforms input data into a fixed-length output. Secure password hashing is designed to be one-way: the original password should not be recoverable from the hash.

Common password-hashing algorithms include bcrypt and Argon2.

For password storage, the application stores the hash rather than the original password and uses the algorithm to verify a submitted password during login. A unique salt must be used for each password.

**Encryption vs. Hashing:**
- Encryption is reversible when the appropriate key is available.
- Hashing is designed not to be reversed.

## Input Validation and Sanitization

- **Validation:** Checks whether input satisfies defined rules or constraints.
- **Sanitization:** Cleans or transforms input to make it safe for a particular context.

Both may be needed, depending on how the input is used.

## Secrets Management

Secrets are sensitive values that must not be exposed, such as:
- Database passwords.
- API keys.
- JWT signing secrets.
- OAuth client secrets.

Do not hardcode secrets in source code or commit them to version control. Use environment variables or dedicated secrets-management tools.

Example:

```js
// Avoid hardcoding secrets
const DB_PASSWORD = "my-secret-password";

// Read the secret from the environment
const dbPassword = process.env.DB_PASSWORD;
```

Environment files such as `.env` should be excluded from version control using `.gitignore`. In production, use the platform's secure environment configuration or a secrets manager.
