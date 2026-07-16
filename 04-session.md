# Context, Inference, Temperature, Tokens and Best Practices

---

# Slide 1 — What Happens After You Press Enter?

When we type a prompt into ChatGPT, Claude, Gemini, or another LLM, the model does not immediately "understand" our request like a human.

Instead, several stages happen in milliseconds:

1. The prompt is converted into tokens.
2. Previous conversation is combined with the prompt.
3. The complete context is sent to the model.
4. The model performs inference.
5. It predicts one token at a time until the response is complete.

Every response is generated token by token.

---

# Slide 2 — Understanding Context

Context is everything the model can currently "see."

It includes:

- the current prompt
- previous conversation
- uploaded documents
- system instructions
- retrieved enterprise documents (RAG)

The model cannot use information that is outside its context window.

Most poor AI responses happen because important context was never provided.

Think of context as the AI's temporary working memory.

---

# Slide 3 — What Is Inference?

Inference is the process of generating an answer.

Contrary to popular belief, the model is not searching Google or querying a database.

Instead, it predicts:

"What is the most likely next token?"

After producing one token, it predicts the next one.

This repeats hundreds or thousands of times until the answer is finished.

Inference is simply continuous next-token prediction.

---

# Slide 4 — Temperature

Temperature controls randomness.

Low Temperature (0–0.3)

- Predictable
- Consistent
- Good for code
- Good for documentation
- Good for SQL

Medium Temperature (0.5–0.8)

- Balanced
- Good for reports
- Emails
- Business writing

High Temperature (0.9–1.5)

- Creative writing
- Brainstorming
- Story generation
- Marketing ideas

Higher temperature increases creativity but also increases variability.

---

# Slide 5 — Understanding Tokens

Large Language Models do not process text as words.

They process tokens.

A token may represent:

- a word
- part of a word
- punctuation
- numbers
- symbols

For example,

"Prompt engineering is fun."

may become several tokens rather than four words.

Tokens determine:

- pricing
- speed
- context size
- response length

Every input token and every generated token contributes to usage cost.

---

# Slide 6 — Context Window

The context window is the maximum number of tokens the model can process at once.

Think of it as RAM rather than hard disk.

As conversations grow longer:

- older messages may be removed
- important instructions may disappear
- answers become less consistent

Large context windows allow:

- long documents
- books
- large codebases
- enterprise knowledge bases

Good prompt engineering keeps only relevant context.

---

# Slide 7 — Why AI Hallucinates

Hallucination occurs when the model generates confident but incorrect information.

Common causes include:

- insufficient context
- vague prompts
- missing data
- conflicting instructions
- requesting facts the model cannot verify

The model always attempts to produce the next likely token—even when it does not actually know the answer.

Hallucinations are prediction errors, not intentional mistakes.

---

# Slide 8 — Common Prompting Mistakes

Typical mistakes include:

- Asking multiple unrelated questions in one prompt
- Assuming the model knows your project
- Not defining the desired output
- Giving vague instructions
- Omitting business constraints
- Asking for "everything"

These mistakes reduce response quality significantly.

---

# Slide 9 — Best Practices

High-quality prompts usually include:

Goal

"What do I want?"

Context

"What should the model know?"

Constraints

"What should it avoid?"

Output Format

"How should the answer be structured?"

Iteration

Refine the prompt after reviewing the first response.

Prompt engineering is an iterative process.

---

# Slide 10 — Key Takeaways

Remember this simple flow:

Prompt
↓

Context

↓

Inference

↓

Temperature

↓

Response

Prompt engineering is not about learning secret prompts.

It is about providing the right information in a way that allows the model to perform better inference.

The better the communication, the better the AI response.