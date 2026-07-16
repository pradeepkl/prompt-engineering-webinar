# Lab: Building and Reusing Prompt Templates in ChatGPT

## Lab Objective

By the end of this lab, participants will be able to:

* create a reusable prompt template;
* identify fixed instructions and variable inputs;
* execute the same template with different values;
* compare outputs;
* improve consistency using constraints and output formats.

## Duration

20–25 minutes

## Tool Required

ChatGPT

## Core Concept

A prompt template contains two parts:

### Fixed instructions

These remain unchanged across executions.

Examples:

* role;
* task;
* evaluation criteria;
* constraints;
* output format.

### Variables

These change each time the template is used.

Examples:

```text
{{meeting_notes}}
{{code}}
{{company}}
{{product}}
{{target_audience}}
```

---

# Lab 1 — Meeting Notes Template

## Scenario

A manager regularly receives unstructured meeting notes and wants consistent meeting summaries.

## Step 1 — Run an ordinary prompt

Paste this into ChatGPT:

```text
Summarize these meeting notes:

The mobile banking release is delayed because security testing is incomplete.
Ravi will coordinate with the security team.
The revised release date is 25 July.
The customer communication must be prepared before 22 July.
There is a risk that the external audit may identify additional issues.
```

## Step 2 — Observe the output

Ask participants to notice:

* the output structure is not explicitly controlled;
* action items may or may not contain owners;
* risks and decisions may be mixed together;
* another execution may produce a different structure.

## Step 3 — Create a reusable template

```text
Role:
You are an experienced executive assistant.

Task:
Convert the meeting notes into structured minutes.

Meeting Notes:
{{meeting_notes}}

Instructions:
- Do not invent information.
- Preserve names, dates, and commitments.
- Clearly separate decisions from action items.
- Mark missing owners or deadlines as "Not specified."

Output Format:

## Executive Summary

## Key Decisions

## Action Items
| Action | Owner | Deadline |

## Risks

## Open Questions
```

## Step 4 — Replace the variable

```text
{{meeting_notes}} =
The mobile banking release is delayed because security testing is incomplete.
Ravi will coordinate with the security team.
The revised release date is 25 July.
The customer communication must be prepared before 22 July.
There is a risk that the external audit may identify additional issues.
```

## Step 5 — Run the same template with new data

Replace only `{{meeting_notes}}`:

```text
The marketing team approved the webinar campaign.
Anita will prepare the LinkedIn posts by Friday.
The registration page is not yet ready.
The team decided to conduct a rehearsal next Tuesday.
No owner was assigned for updating the speaker biography.
```

## Observation

The content changes, but the structure remains consistent.

## Learning

A template converts an irregular task into a repeatable process.

---

# Lab 2 — Java Code Review Template

## Scenario

A development team wants every code review to follow the same quality criteria.

## Step 1 — Use this reusable template

```text
Role:
You are a senior Java architect.

Task:
Review the following Java code.

Code:
{{java_code}}

Evaluation Criteria:
- correctness;
- null safety;
- exception handling;
- readability;
- performance;
- modern Java practices.

Constraints:
- Explain only issues visible in the supplied code.
- Do not assume missing business requirements.
- Prioritize significant issues over stylistic preferences.
- Preserve the original behaviour unless it is clearly defective.

Output Format:

## Overall Assessment

## Findings
| Severity | Issue | Why It Matters | Suggested Fix |

## Revised Code

## Key Takeaway
```

## Step 2 — First input

```java
public int getDiscount(String customerId) {
    Map<String, Integer> discounts = new HashMap<>();
    discounts.put("C101", 10);
    return discounts.get(customerId);
}
```

## Step 3 — Discuss the response

The expected important finding is that `Map.get()` may return `null`, and implicit unboxing to `int` may cause a `NullPointerException`.

## Step 4 — Second input

Replace only `{{java_code}}`:

```java
public List<String> getActiveUsers(List<User> users) {
    List<String> result = new ArrayList<>();

    for (User user : users) {
        if (user.isActive() == true) {
            result.add(user.getName());
        }
    }

    return result;
}
```

## Observation

The review criteria and response format remain unchanged, even though the code changes.

## Learning

Prompt templates can standardize AI-assisted engineering practices across a team.

---

# Lab 3 — Business Proposal Evaluation Template

## Scenario

A business leader wants to compare different proposals using the same decision criteria.

## Template

```text
Role:
You are a business strategy advisor.

Objective:
Evaluate the following proposal.

Proposal:
{{proposal}}

Business Context:
{{business_context}}

Evaluate:
- customer problem;
- target market;
- revenue potential;
- implementation cost;
- operational complexity;
- major risks;
- strategic fit.

Constraints:
- Separate facts from assumptions.
- Do not present assumptions as verified evidence.
- Identify missing information.
- Do not make a final investment decision on behalf of the user.

Output Format:

## Proposal Summary

## Strengths

## Weaknesses

## Assumptions

## Key Risks

## Missing Information

## Evaluation Score
Score each category from 1 to 5.

## Recommended Next Step
```

## First set of variables

```text
{{proposal}} =
Launch a paid three-hour video course based on an existing technical book.

{{business_context}} =
The author already has the manuscript, diagrams, website, and domain expertise,
but currently has a limited social-media audience.
```

## Second set of variables

```text
{{proposal}} =
Launch a premium skincare face cleanser through a contract manufacturer.

{{business_context}} =
The founder understands digital marketing but has limited experience in cosmetic
formulation, regulatory compliance, and physical-product distribution.
```

## Observation

Because the evaluation framework remains fixed, the two proposals can be compared more fairly.

## Learning

Templates reduce the chance that evaluation criteria change from one decision to another.

---

# Lab 4 — Multi-Channel Marketing Template

## Scenario

A marketing team wants to convert one campaign idea into content for multiple channels.

## Template

```text
Role:
You are a B2B content marketing specialist.

Product:
{{product}}

Target Audience:
{{target_audience}}

Campaign Objective:
{{campaign_objective}}

Key Message:
{{key_message}}

Tone:
{{tone}}

Constraints:
- Do not make unsupported claims.
- Keep the core message consistent across channels.
- Adapt the length and style for each platform.
- Use clear and professional language.
- Avoid excessive emojis and hashtags.

Generate:

## LinkedIn Post
Maximum 150 words.

## Email Subject
Maximum 50 characters.

## Email Preview Text
Maximum 90 characters.

## Instagram Caption
Maximum 100 words.

## YouTube Short Hook
Maximum 20 words.

## Call to Action

## Five Relevant Hashtags
```

## Sample variables

```text
{{product}} =
Prompt Engineering Webinar

{{target_audience}} =
Managers, developers, architects, and business leaders

{{campaign_objective}} =
Increase webinar registrations

{{key_message}} =
Better prompts lead to more reliable and useful AI outputs.

{{tone}} =
Professional, practical, and approachable
```

## Second execution

Change only these variables:

```text
{{product}} =
Modern Java Book

{{target_audience}} =
Intermediate and senior Java developers

{{campaign_objective}} =
Increase visits to the book landing page

{{key_message}} =
Modern Java is about expressing intent, not merely using newer syntax.

{{tone}} =
Authoritative, educational, and curiosity-driven
```

## Observation

One controlled template produces several channel-specific assets without losing message consistency.

## Learning

A prompt template can act as a lightweight content-production workflow.

---

# Lab 5 — Prompt Template Generator

## Scenario

Participants use ChatGPT to create a new prompt template for their own work.

## Meta-Template

```text
Role:
You are an expert prompt designer.

Task:
Create a reusable prompt template for the following use case:

{{use_case}}

Intended User:
{{intended_user}}

Required Output:
{{required_output}}

The template must contain:
- role;
- objective;
- context;
- input variables;
- instructions;
- constraints;
- output format;
- quality checks.

Design Requirements:
- Use clear vendor-neutral language.
- Place variables inside double curly braces.
- Do not include example values inside the final template.
- Do not require hidden reasoning or private chain-of-thought.
- Ask for concise justification or evidence where reasoning is needed.
- Make the template suitable for repeated use.

Return:

## Template Name

## Variables

## Reusable Prompt Template

## Usage Notes
```

## Sample execution

```text
{{use_case}} =
Evaluate a software architecture proposal.

{{intended_user}} =
Software architects and engineering managers.

{{required_output}} =
A structured review covering scalability, security, reliability,
maintainability, cost, risks, and recommendations.
```

## Participant exercise

Ask each participant to replace the variables with a task from their own work, such as:

* generating weekly status reports;
* analysing customer feedback;
* reviewing requirements;
* preparing test cases;
* evaluating resumes;
* creating project risk reports.

## Learning

Generative AI can help design reusable prompts, but the user must still validate the template, variables, constraints, and output quality.

---

# Final Comparison Exercise

Ask participants to compare the five templates.

| Template Element | Purpose                                           |
| ---------------- | ------------------------------------------------- |
| Role             | Establishes the required expertise or perspective |
| Objective        | Defines the desired outcome                       |
| Context          | Supplies background needed for the task           |
| Variables        | Identify information that changes                 |
| Instructions     | Explain what the model must do                    |
| Constraints      | Establish boundaries and prevent unwanted output  |
| Output format    | Makes the result consistent and reusable          |
| Quality checks   | Improve reliability and completeness              |

---

# Live Demonstration Sequence

For each demo:

1. Show the complete template.
2. Highlight the variables.
3. insert the first set of values.
4. Run the prompt.
5. Replace only the variables.
6. Run it again.
7. Compare the two outputs.
8. Ask the audience what remained fixed and what changed.

---

# Key Takeaway

A normal prompt solves one immediate task.

A prompt template creates a repeatable method for solving an entire category of tasks.

The value of the template comes from:

* reusable instructions;
* clearly defined variables;
* consistent evaluation criteria;
* controlled output structure;
* easier testing and improvement;
* reduced variation between users and executions.
