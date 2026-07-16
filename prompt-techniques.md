# Lab: From a Basic Prompt to a Context-Rich Prompt

## Lab Objective

By the end of this lab, participants will be able to:

* understand what a basic prompt is;
* observe the limitations of prompts with little context;
* learn how providing business context improves AI responses;
* recognize that context is often more valuable than prompt complexity.

---

# Tool Required

ChatGPT

---

# Core Concept

Most users start with prompts like:

> "Create user stories."

The AI can certainly generate an answer.

But without context, it must make assumptions.

The result is often generic.

By supplying the right context, the AI produces output that is significantly more relevant and actionable.

---

# Case Study

A bank is developing a **Mobile Banking Application**.

The Product Owner needs user stories for the development team.

---

# Lab 1 — Basic Prompt (No Context)

## Step 1

Ask ChatGPT:

```text
Create user stories for a mobile banking application.
```

---

## Typical Output

Participants will notice responses such as:

* Login
* View Balance
* Transfer Money
* View Transactions
* Change Password

These stories are technically correct.

However, they are also:

* generic;
* applicable to almost every banking application;
* lacking business priorities;
* missing acceptance criteria;
* missing assumptions;
* not tailored to any organization.

---

## Discussion

Ask the audience:

* Which bank is this for?
* Who are the users?
* What kind of banking application?
* Retail or corporate?
* Existing customers or new customers?
* Any regulatory requirements?
* What release are we building?

The answer is:

**The AI doesn't know.**

Therefore, it fills the gaps with reasonable assumptions.

---

# Lab 2 — Adding Business Context

Now provide the same task with business context.

```text
Our organization is building a mobile banking application for retail customers.

Project Context

• Existing internet banking customers can use the same credentials.
• First release focuses only on domestic payments.
• International transfers are not part of this release.
• The application targets Android and iOS.
• Security is the highest priority.
• Multi-factor authentication is mandatory.
• The bank wants to reduce branch visits by enabling self-service.
• Target users are customers between 25 and 60 years old.
• The MVP will be delivered in three months.

Task

Create user stories for the MVP.
Include acceptance criteria for each story.
```

---

## Compare the Results

The response is now likely to include:

* MFA login
* Self-service registration
* Domestic beneficiary management
* Secure fund transfer
* Account balance
* Transaction history
* Profile management
* Acceptance criteria
* Business-oriented priorities

The output becomes far more useful because the AI understands the project's constraints and goals.

---

## Learning

Adding context reduced ambiguity.

The AI no longer needed to guess.

Instead, it generated stories aligned with the project's objectives.

---

# Case Study 2

A retail company is developing an **Inventory Management System**.

---

# Lab 3 — Basic Prompt

Ask ChatGPT:

```text
Create user stories for an inventory management system.
```

---

## Typical Output

The response usually includes:

* Add Product
* Delete Product
* Update Product
* Search Product
* View Inventory

Again, these are generic and could apply to almost any inventory solution.

---

# Lab 4 — Context-Rich Prompt

```text
Our company operates 120 retail supermarkets across India.

Project Context

• The system replaces spreadsheets currently used by stores.
• Inventory is managed independently by each store.
• Head office needs consolidated inventory reports.
• Products include grocery items with expiry dates.
• Fast-moving products must trigger automatic reorder alerts.
• Managers should receive low-stock notifications.
• Warehouse transfers are supported.
• The first release excludes supplier management.
• Store managers are the primary users.

Task

Create user stories for the first release.

For each story provide:

- User Story
- Business Value
- Acceptance Criteria
- Priority
```

---

## Compare the Results

The response is now likely to include:

* Monitor expiring products
* Receive low-stock alerts
* Transfer inventory between stores
* Consolidated reporting
* Automatic reorder notifications
* Store-specific inventory management
* Clearly defined acceptance criteria
* Prioritized backlog

The stories now reflect the business domain instead of generic inventory features.

---

# Side-by-Side Comparison

| Basic Prompt               | Context-Rich Prompt          |
| -------------------------- | ---------------------------- |
| Generic                    | Business-specific            |
| AI makes assumptions       | AI uses supplied facts       |
| Limited business value     | Aligned with project goals   |
| No priorities              | Business-driven priorities   |
| Few implementation details | Rich acceptance criteria     |
| Difficult to use directly  | Ready for backlog refinement |

---

# Discussion Questions

Ask the audience:

* Which response would you share with your development team?
* Which response requires less manual editing?
* Did we use any advanced prompt engineering technique?
* What changed?

Expected answer:

**Only the context changed.**

---

# Key Learning

Before learning advanced techniques such as role prompting, few-shot prompting, prompt templates, or structured outputs, understand this principle:

> **The quality of an AI response depends heavily on the quality of the context you provide.**

A simple prompt with rich business context often produces a better result than a sophisticated prompt with little or no context.

---

# Takeaway

A basic prompt asks **what** you want.

A context-rich prompt explains **what**, **why**, **for whom**, and **under what constraints**.

That additional information enables the AI to produce responses that are significantly more relevant, actionable, and aligned with business objectives.
