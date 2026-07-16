I actually think this is **much stronger** from a teaching perspective.

Using the **same feature ("Application Security / Login")** for both personas demonstrates that **prompt engineering is domain-independent**. The difference is not the feature, but **the objective**.

---

# Demo 1 — Manager Perspective

## Goal: From Idea → Product Backlog

### Business Scenario

> Your company is building a new **Application Security module** for an enterprise SaaS platform.

The audience is a **Product Manager**.

Each prompt becomes progressively richer.

---

## Prompt 1 — Basic Prompt

```text
Create user stories for implementing application login.
```

### Output

* Login page
* Forgot password
* Change password

**Observation**

> Generic features.

---

## Prompt 2 — Add Context

```text
We are building an enterprise SaaS application used by banks.

Create user stories for implementing application login.
```

### New output

* Password policy
* Session timeout
* Audit logging
* MFA
* Account lockout

**Observation**

The domain immediately changes the response.

---

## Prompt 3 — Add Constraints

```text
We are building an enterprise banking application.

Generate exactly 12 user stories.

For each story include

• Epic
• User Story
• Acceptance Criteria
• Priority
```

### New output

Now looks like a Jira backlog.

---

## Prompt 4 — Add Role

```text
Act as a Senior Product Manager responsible for enterprise security products.

Generate the backlog.
```

### New output

Now starts thinking about

* compliance
* security
* user experience
* deployment sequencing

instead of simply listing features.

---

## Prompt 5 — Complete Enterprise Prompt

```text
Act as a Senior Product Manager designing the security module for a banking platform.

Business Context

The application serves 50,000 users.

Support

• Employees
• Customers
• Partners

Authentication

• OAuth2
• SSO
• MFA

Business Goals

• Reduce unauthorized access
• Improve user experience
• Meet compliance requirements

Generate

• Epics
• Features
• User Stories
• Acceptance Criteria
• Dependencies
• KPIs

KPIs

• Login success rate

• MFA adoption

• Average login time

• Failed login attempts

• Password reset success

Return as a Markdown table.
```

---

### What the audience sees

Basic Prompt

↓

Feature list

↓

Context

↓

Backlog

↓

Role

↓

Enterprise Product Thinking

↓

KPIs

↓

Release Planning

---

# Demo 2 — Developer Perspective

Exactly the same feature.

Now the objective changes.

Instead of planning,

we build it.

---

## Prompt 1 — Basic Prompt

```text
Implement login functionality using Spring Boot.
```

Output

* Controller
* Service
* Password check

Nothing more.

---

## Prompt 2 — Add Technology Context

```text
Implement login using

Spring Boot 3

Spring Security.
```

Now includes

* SecurityFilterChain
* BCrypt
* UserDetailsService

Already much better.

---

## Prompt 3 — Add Security Context

```text
Implement authentication using

Spring Boot 3

Spring Security

OAuth2

JWT
```

Now AI explains

* OAuth2 flow
* JWT generation
* Token validation

---

## Prompt 4 — Add Constraints

```text
Implement enterprise authentication.

Requirements

• OAuth2 Authorization Server

• JWT

• Refresh Tokens

• Stateless

• Spring Boot 3.5

Deliver

• Architecture

• Configuration

• Source code

• Security flow
```

Now the answer changes dramatically.

Instead of code,

you receive architecture.

---

## Prompt 5 — Complete Enterprise Prompt

```text
Act as a Principal Security Architect.

Design authentication for an enterprise banking platform.

Requirements

Authentication

• OAuth2

• JWT

• Refresh Tokens

Authorization

• RBAC

• Fine-grained Scopes

• Claims

Identity

• LDAP

• Azure AD

• Keycloak

Security

• MFA

• Password hashing

• RSA signing

• Key rotation

• Rate limiting

Authorization

Map JWT claims to application roles.

Support

• ADMIN

• MANAGER

• CUSTOMER

Deliver

1 Architecture

2 Authentication flow

3 Authorization flow

4 Spring Security configuration

5 JWT claim design

6 Claims-to-role mapping

7 Sample code

8 Unit Tests

9 Integration Tests

10 Security Best Practices
```

---

## Prompt 6 — Add Testing

This is where developers usually say **"Wow."**

```text
Using the implementation above,

generate a complete test suite.

Include

• JUnit 5

• Mockito

• Spring Security Test

• MockMvc

Write tests for

• Successful login

• Invalid password

• Expired JWT

• Invalid signature

• Missing scope

• Missing claim

• Role mismatch

• Expired refresh token

• Unauthorized endpoint

Target at least 95% code coverage.
```

Now AI generates

* Unit Tests
* Integration Tests
* MockMvc
* Test JWTs
* Edge cases
* Negative scenarios

This is a dramatic improvement over the initial "implement login" prompt.

---

# Final Slide

| Same Feature      | Manager                    | Developer                               |
| ----------------- | -------------------------- | --------------------------------------- |
| Objective         | Product Planning           | Implementation                          |
| Output            | Epics & Backlog            | Architecture & Code                     |
| Context           | Business                   | Technical                               |
| Constraints       | KPIs & Acceptance Criteria | Frameworks & Security                   |
| Role              | Product Manager            | Security Architect                      |
| Final Deliverable | Release-ready backlog      | Production-ready implementation + tests |

## Closing Message

> **Prompt engineering is not about asking better questions. It's about providing enough business and technical context so AI can produce work products that are immediately useful to your role.**

This approach has another advantage: both demos build on the same feature (enterprise login security), so the audience can focus on how **the prompt evolves**, rather than mentally switching to a different business problem. It also naturally transitions into later sessions on prompt templates, personas, testing, and agentic AI.
