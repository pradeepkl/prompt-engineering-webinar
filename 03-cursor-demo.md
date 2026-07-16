# Cursor Agent Task — Build an OAuth2 and JWT Security Demo

Act as a **senior Java security architect and Spring Boot developer**.

Create a complete, runnable demonstration project that shows how application login evolves into an enterprise-style authentication and authorization solution using:

* Java 21
* Maven
* Spring Boot 3.x
* Spring Security 6
* Spring Authorization Server
* OAuth 2.0
* JWT access tokens
* Refresh tokens
* Scopes
* Custom JWT claims
* Application roles
* JUnit 5
* Mockito
* Spring Security Test
* MockMvc

The project will be used in a live prompt-engineering webinar. Prioritize:

* Clear architecture
* Minimal setup
* Readable code
* Reliable execution
* Meaningful tests
* Easy demonstration

Do not over-engineer the solution.

---

## 1. Objective

Bootstrap a Maven project that demonstrates this complete flow:

1. A user authenticates with a username and password.
2. The authorization server issues a signed JWT access token.
3. The JWT contains scopes, user identity, and application roles.
4. The resource API validates the JWT.
5. Spring Security converts JWT claims into authorities.
6. Endpoints are protected using scopes and application roles.
7. Automated tests verify successful and unsuccessful scenarios.

---

## 2. Project Structure

Create a Maven multi-module project with this structure:

```text
security-demo/
├── pom.xml
├── README.md
├── auth-server/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   └── resources/
│       └── test/
│           └── java/
└── resource-api/
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/
        │   └── resources/
        └── test/
            └── java/
```

Use the base package:

```text
com.example.securitydemo
```

---

## 3. Authorization Server

Create an OAuth2 authorization server in the `auth-server` module.

Use Spring Authorization Server and configure it using current, non-deprecated Spring Security APIs.

### Registered client

Create one OAuth2 client with:

```text
Client ID: webinar-client
Client Secret: webinar-secret
```

Encode the client secret using a proper `PasswordEncoder`.

Support:

* Authorization Code
* Refresh Token

Configure these scopes:

```text
openid
profile
accounts.read
accounts.write
transactions.read
transactions.approve
```

Use redirect URIs suitable for local demonstration.

Do not use the deprecated password grant.

---

## 4. Demo Users

Use an in-memory user store for simplicity.

Create these users:

### Customer

```text
Username: customer
Password: customer123
Roles:
- CUSTOMER
```

### Manager

```text
Username: manager
Password: manager123
Roles:
- CUSTOMER
- MANAGER
```

### Administrator

```text
Username: admin
Password: admin123
Roles:
- ADMIN
```

Encode all passwords using BCrypt.

Keep the demo credentials in configuration or clearly labelled demo-only code.

---

## 5. JWT Configuration

Sign JWT access tokens using RSA keys.

For local development:

* Generate or load an RSA key pair.
* Keep the implementation self-contained.
* Do not require cloud services or external secrets.
* Clearly document that production keys must come from a secure key-management system.

Include these JWT claims:

```text
sub
preferred_username
roles
scope
iss
iat
exp
```

The custom `roles` claim must contain application roles such as:

```json
[
  "CUSTOMER",
  "MANAGER"
]
```

Add a clear component responsible for customizing JWT claims.

Do not place claim-customization logic directly inside unrelated configuration methods.

---

## 6. Resource API

Create a protected REST API in the `resource-api` module.

Configure it as an OAuth2 Resource Server that validates JWT access tokens issued by the authorization server.

Provide these endpoints:

### Public endpoint

```http
GET /api/public
```

Expected access:

```text
No authentication required
```

### User profile

```http
GET /api/profile
```

Expected access:

```text
Any authenticated user
```

Return:

* Username
* Roles
* Scopes

### Read accounts

```http
GET /api/accounts
```

Required scope:

```text
accounts.read
```

### Update account

```http
POST /api/accounts
```

Required scope:

```text
accounts.write
```

### Read transactions

```http
GET /api/transactions
```

Required scope:

```text
transactions.read
```

### Approve transaction

```http
POST /api/transactions/{transactionId}/approve
```

Required conditions:

```text
Scope: transactions.approve
Role: MANAGER
```

### Administration endpoint

```http
GET /api/admin/audit
```

Required role:

```text
ADMIN
```

Return small sample JSON responses. A database is not required for business data.

---

## 7. Claims-to-Authorities Mapping

Implement a custom JWT authentication converter.

Map OAuth2 scopes to authorities using this convention:

```text
accounts.read
→ SCOPE_accounts.read
```

Map roles from the custom `roles` claim using this convention:

```text
MANAGER
→ ROLE_MANAGER
```

The authenticated principal must therefore contain both:

```text
SCOPE_transactions.approve
ROLE_MANAGER
```

Keep this mapping in a dedicated class.

Add comments explaining the difference between:

* Scopes
* Claims
* Roles
* Granted authorities

---

## 8. Security Rules

Use request-level and method-level authorization where appropriate.

Enable method security.

Use expressions such as:

```java
hasAuthority("SCOPE_accounts.read")
```

```java
hasRole("ADMIN")
```

```java
hasAuthority("SCOPE_transactions.approve")
    && hasRole("MANAGER")
```

Configure the application as stateless where appropriate.

Disable CSRF only for stateless API endpoints where that decision is valid. Do not disable security controls without explaining why.

Return correct HTTP status codes:

```text
401 — Missing or invalid authentication
403 — Authenticated but insufficient permissions
```

---

## 9. Error Responses

Create consistent JSON error responses for authentication and authorization failures.

Use a structure similar to:

```json
{
  "status": 403,
  "error": "Forbidden",
  "message": "Insufficient permissions",
  "path": "/api/transactions/123/approve",
  "timestamp": "..."
}
```

Implement:

* Custom authentication entry point
* Custom access-denied handler

Avoid exposing stack traces or sensitive token details.

---

## 10. Unit Tests

Write focused unit tests for important custom components.

Use JUnit 5 and Mockito.

Include tests for:

### JWT claim customization

Verify that:

* Username is added.
* User roles are added.
* Multiple roles are preserved.
* Scopes remain available.

### Claims-to-authorities conversion

Verify that:

* Scopes become `SCOPE_` authorities.
* Roles become `ROLE_` authorities.
* Multiple scopes are mapped.
* Multiple roles are mapped.
* A missing roles claim is handled safely.
* An empty scopes claim is handled safely.

### Service or domain logic

Where service classes exist, test them independently without loading the Spring application context.

Do not create meaningless tests for getters, setters, records, or framework configuration.

---

## 11. Resource API Security Tests

Use:

* Spring Boot Test
* Spring Security Test
* MockMvc
* `jwt()` request post-processor where appropriate

Test the following scenarios.

### Public access

```text
GET /api/public
→ 200 without a token
```

### Authentication required

```text
GET /api/profile
→ 401 without a token
```

### Authenticated profile

```text
GET /api/profile
→ 200 with a valid JWT
```

Verify that the response contains the expected:

* Username
* Roles
* Scopes

### Account read permitted

```text
GET /api/accounts
Scope: accounts.read
→ 200
```

### Account read denied

```text
GET /api/accounts
No accounts.read scope
→ 403
```

### Account update permitted

```text
POST /api/accounts
Scope: accounts.write
→ 200 or 201
```

### Account update denied

```text
POST /api/accounts
Only accounts.read scope
→ 403
```

### Transaction approval permitted

```text
POST /api/transactions/1001/approve
Scope: transactions.approve
Role: MANAGER
→ 200
```

### Transaction approval denied because of role

```text
POST /api/transactions/1001/approve
Scope: transactions.approve
Role: CUSTOMER
→ 403
```

### Transaction approval denied because of scope

```text
POST /api/transactions/1001/approve
Role: MANAGER
Missing transactions.approve scope
→ 403
```

### Admin endpoint permitted

```text
GET /api/admin/audit
Role: ADMIN
→ 200
```

### Admin endpoint denied

```text
GET /api/admin/audit
Role: MANAGER
→ 403
```

---

## 12. JWT Validation Tests

Add tests for important token-validation failures where practical.

Cover:

* Expired JWT
* Invalid signature
* Malformed token
* Missing required scope
* Missing required role

Use actual token-validation tests for cryptographic failures where feasible.

Use Spring Security Test JWT support for endpoint authorization tests.

Do not manually construct fake JWT strings when Spring testing utilities provide a safer alternative.

---

## 13. Authorization Server Tests

Add integration tests for the authorization server configuration.

Verify:

* The authorization server starts.
* OAuth2 metadata is available.
* The JWK Set endpoint is available.
* The registered client exists.
* Passwords and client secrets are encoded.
* JWT customization adds application roles.
* Refresh-token support is configured.

Where a complete browser-based authorization-code test would make the demo fragile or excessively complex, test the underlying configuration and document the manual browser flow.

---

## 14. README

Create a detailed `README.md` containing:

### Architecture

Explain:

```text
User
→ Authorization Server
→ JWT Access Token
→ Resource API
→ Scope and Role Validation
```

Include a Mermaid diagram.

### Security concepts

Explain briefly:

* Authentication
* Authorization
* OAuth2
* JWT
* Scope
* Claim
* Application role
* Granted authority
* Refresh token

### Running the project

Provide exact commands:

```bash
mvn clean test
```

```bash
mvn spring-boot:run -pl auth-server
```

```bash
mvn spring-boot:run -pl resource-api
```

Include ports and local URLs.

### Demo flow

Document:

1. Start the authorization server.
2. Start the resource API.
3. Authenticate as a demo user.
4. Obtain an authorization code.
5. Exchange it for access and refresh tokens.
6. Decode the JWT.
7. Show scopes and roles.
8. Call an allowed endpoint.
9. Call a forbidden endpoint.
10. Run the test suite.

Provide usable `curl` commands where possible.

For browser-dependent authorization-code steps, provide the exact URL and explain what the presenter should do.

### Expected claims

Provide a decoded JWT payload example:

```json
{
  "sub": "customer",
  "preferred_username": "customer",
  "roles": [
    "CUSTOMER"
  ],
  "scope": [
    "openid",
    "profile",
    "accounts.read"
  ],
  "iss": "http://localhost:9000",
  "iat": 1710000000,
  "exp": 1710000900
}
```

### Production considerations

Clearly distinguish this demonstration from production deployment.

Mention:

* External identity providers
* Secure secret storage
* Key rotation
* HTTPS
* Database-backed users
* Token revocation
* Refresh-token rotation
* Audit logging
* Rate limiting
* MFA
* Observability
* Secure configuration management

---

## 15. Code Quality Requirements

Follow these rules:

* Use constructor injection.
* Avoid field injection.
* Avoid deprecated APIs.
* Use records for simple immutable response DTOs.
* Use meaningful class and method names.
* Keep security configuration readable.
* Separate configuration, controllers, services, DTOs, and converters.
* Do not use wildcard imports.
* Do not commit generated build files.
* Do not expose secrets in logs.
* Do not log complete JWTs.
* Do not add unnecessary dependencies.
* Do not create placeholder methods.
* Do not leave TODO comments in the final implementation.
* Do not suppress test failures.

---

## 16. Execution Instructions

Work autonomously through the following sequence:

1. Inspect the current directory.
2. If no suitable project exists, create the complete project.
3. Create the parent Maven build.
4. Implement the authorization server.
5. Implement the resource API.
6. Implement JWT claim customization.
7. Implement claims-to-authorities mapping.
8. Add protected endpoints.
9. Add consistent security error handling.
10. Add unit tests.
11. Add security integration tests.
12. Add the README.
13. Run the complete Maven test suite.
14. Fix compilation errors and failing tests.
15. Repeat until the build passes.

Do not stop after generating files.

Do not merely describe the implementation.

Actually create the project, run the tests, inspect failures, and correct them.

---

## 17. Validation Commands

Run at least:

```bash
mvn clean test
```

Also verify that each application can start independently.

When practical, run:

```bash
mvn spring-boot:run -pl auth-server
```

and:

```bash
mvn spring-boot:run -pl resource-api
```

Confirm that there are no port conflicts, missing beans, invalid issuer settings, or circular dependencies.

---

## 18. Final Response

After completing the work, provide a concise summary containing:

### Files created

List the important files and modules.

### Architecture implemented

Summarize:

* Authorization server
* OAuth2 flow
* JWT signing and validation
* Scopes
* Claims
* Role mapping
* Protected endpoints

### Tests implemented

Summarize the positive and negative scenarios.

### Validation result

Report:

* Build status
* Number of tests executed
* Number of failures
* Commands executed

### Demo instructions

Provide the shortest reliable sequence for demonstrating the application during the webinar.

### Limitations

Mention any functionality simplified specifically for the demo.

The task is complete only when:

```text
mvn clean test
```

passes successfully.
