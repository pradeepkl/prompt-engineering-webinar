# Session 3 — Prompt Engineering Fundamentals
## Companion Notes for the Presenter

---

# Slide 1 — What is Prompt Engineering?

Prompt engineering is the practice of communicating effectively with an AI model to obtain the desired outcome.

Contrary to popular belief, prompt engineering is not about finding secret phrases or "magic prompts." It is about expressing your intent clearly, providing enough context, and guiding the model toward the expected result.

Think of prompt engineering as writing a clear specification for a highly capable digital assistant. The better your instructions, the better the outcome.

One important point to emphasize is that prompt engineering is becoming a fundamental professional skill. Whether you are a manager, developer, analyst, or business leader, the ability to communicate effectively with AI can significantly improve productivity.

---

# Slide 2 — Why Prompt Engineering Matters

Large Language Models do not think like humans. They generate responses by predicting the most probable sequence of tokens based on the information available in the prompt and their training.

They cannot infer unstated business goals, organizational policies, or personal expectations.

For example, asking:

> "Write user stories."

and asking:

> "Generate five Agile user stories for an online banking login feature including acceptance criteria."

will produce dramatically different results.

Prompt engineering minimizes ambiguity and reduces the number of iterations required to obtain useful responses.

---

# Slide 3 — Prompting is Requirement Writing

A useful analogy is software development.

A software team cannot build a successful product from vague requirements.

Similarly, AI performs best when the problem is clearly defined.

Whenever writing a prompt, think about the same questions you would ask while gathering requirements:

- What is the objective?
- Who is the audience?
- What business problem are we solving?
- What output do we expect?
- Are there any constraints?

The AI relies entirely on the information you provide.

---

# Slide 4 — Prompt Maturity Levels

Prompt engineering evolves through multiple levels of refinement.

At the simplest level, a prompt consists of only a request.

As more information is added, the AI has fewer assumptions to make.

The maturity typically progresses as follows:

1. Basic request
2. Context
3. Constraints
4. Role assignment
5. Examples
6. Multi-step prompting

Each additional layer reduces uncertainty and generally produces more reliable responses.

This maturity model also serves as a practical framework for improving prompts iteratively.

---

# Slide 5 — Level 1: Basic Prompt

A basic prompt contains only the task.

Example:

> Write user stories for a login feature.

The AI has to make numerous assumptions.

Questions that remain unanswered include:

- What domain?
- What users?
- What level of detail?
- What format?
- How many stories?

Because of these missing details, responses are often generic and inconsistent.

Basic prompts are useful for brainstorming but not for production-quality outputs.

---

# Slide 6 — Level 2: Add Context

Context tells the AI where the problem exists.

For example:

> Our application is an online banking platform. Generate user stories for the customer login feature.

The AI now understands:

- the industry
- likely security requirements
- domain terminology
- user expectations

The same model produces significantly better results simply because it understands the environment.

Context is often the single biggest improvement you can make to a prompt.

---

# Slide 7 — Level 3: Add Constraints

Constraints define boundaries.

Without constraints, the AI has enormous freedom.

Constraints can include:

- maximum length
- number of items
- writing style
- language
- formatting
- audience
- technologies
- assumptions

Example:

- Generate exactly five user stories.
- Include acceptance criteria.
- Return the output as a Markdown table.
- Keep the response within one page.

Constraints improve consistency and make outputs easier to review and reuse.

---

# Slide 8 — Level 4: Assign a Role

Role prompting changes the perspective from which the AI responds.

Examples include:

- Product Manager
- Solution Architect
- Security Engineer
- Marketing Specialist
- Technical Writer
- Business Analyst

For example:

> Act as a Senior Product Manager.

The AI begins using terminology, priorities, and reasoning more closely aligned with that role.

It is important to explain that the AI is not actually becoming an expert. It is predicting responses that resemble how someone in that role might communicate.

---

# Slide 9 — Level 5: Provide Examples

Examples are among the most powerful prompting techniques.

Instead of describing the desired format, demonstrate it.

For instance, provide one correctly written Agile user story and ask the AI to generate five more using the same structure.

Examples reduce ambiguity, improve formatting consistency, and establish expectations.

This technique is commonly called **Few-Shot Prompting** because the model learns the desired pattern from a small number of examples.

---

# Slide 10 — Anatomy of an Effective Prompt

Most high-quality prompts consist of several building blocks.

A useful mental checklist is:

- Objective
- Context
- Role
- Constraints
- Output Format
- Examples (optional)

Not every prompt requires every component.

However, understanding these building blocks helps you diagnose why a prompt may not be producing the expected results.

---

# Slide 11 — Prompt Evolution

One of the best ways to teach prompt engineering is to demonstrate gradual refinement.

Start with:

> Write user stories.

Then add context.

Then constraints.

Then a role.

Finally, specify the output format and provide examples.

Ask participants what changed after each iteration.

The important lesson is that the AI model did not change.

Only the quality of the instructions improved.

---

# Slide 12 — Common Prompting Mistakes

Some of the most common mistakes include:

- Being overly vague.
- Combining multiple unrelated tasks into one prompt.
- Forgetting to specify the audience.
- Not defining the output format.
- Expecting AI to know organization-specific information.
- Assuming the first response is always the best response.

Prompt engineering is iterative.

Refining prompts is a normal part of working with AI.

---

# Slide 13 — Best Practices

Some practical recommendations include:

- Clearly define the objective.
- Add relevant business context.
- Break complex problems into smaller tasks.
- Specify formatting requirements.
- Use examples when consistency matters.
- Review and refine prompts iteratively.
- Treat AI as a collaborative assistant rather than a search engine.

These practices work across almost every modern Large Language Model.

---

# Slide 14 — Key Takeaways

Summarize the session by reinforcing these ideas:

Prompt engineering is fundamentally about communication.

AI produces better results when ambiguity is reduced.

Context, constraints, and roles help guide the model toward the desired outcome.

Examples establish patterns and improve consistency.

Prompt engineering is an iterative skill that improves with practice.

---

# Slide 15 — Live Demonstration

The demonstration should follow a progressive approach.

Step 1:
Use a very basic prompt.

Observe the generic output.

Step 2:
Add business context.

Observe the improvement.

Step 3:
Introduce constraints.

Notice the increased consistency.

Step 4:
Assign a professional role.

Observe changes in terminology and reasoning.

Step 5:
Provide an example.

Compare the final output against the initial response.

Conclude by emphasizing:

> The AI model remained the same throughout the demonstration.

> The quality improved because the prompt became clearer, more complete, and more structured.

This reinforces the central message of the session: **Prompt engineering is the skill of translating human intent into precise instructions that AI can understand and execute effectively.**