# Session — Teaching AI How You Think

---

# From Questions to Professional Analysis

One of the biggest misconceptions about prompt engineering is that it is about discovering "magic prompts."

In reality, prompt engineering is about teaching the AI how you approach a problem.

Consider hiring three different equity research analysts.

The first analyst receives only one instruction:

> "Find good companies to invest in."

The second analyst receives your investment philosophy and a sample research report.

The third analyst receives your complete investment framework, including financial screening criteria, valuation metrics, conference call analysis, risk assessment, and the expected report structure.

Which analyst is most likely to produce a professional research report?

Almost everyone would choose the third analyst.

Large Language Models work in exactly the same way.

The better we communicate our objectives, methodology, and expectations, the better the AI performs.

This session demonstrates that progression using a value investing case study.

---

# Zero-Shot Prompting

Zero-shot prompting is the simplest way of interacting with an AI model.

The model receives only the task without any examples or guidance on how the answer should be produced.

## Example Prompt

```text
Act as a stock research analyst.

Suggest five Indian companies suitable for long-term value investing.
```

The model relies entirely on its existing knowledge.

Typical responses include well-known companies along with a brief explanation of why they may be attractive investments.

Although the response is often useful, it usually lacks:

- a consistent evaluation framework;
- financial screening criteria;
- valuation analysis;
- management commentary;
- business risks;
- comparison between companies.

The AI is answering the question, but it does not yet understand **how you make investment decisions.**

---

# Few-Shot Prompting

Instead of asking the AI to generate recommendations immediately, we first demonstrate the type of analysis we expect.

The example becomes a pattern that the AI learns and reproduces.

## Example Prompt

```text
You are an equity research analyst.

Evaluate companies using the following format.

------------------------------------------------

Company

ABC Industries

Investment Style

Value Investing

Evaluation

✓ Market Capitalization above ₹20,000 Crore

✓ ROCE above 25%

✓ ROE above 20%

✓ Debt-to-Equity below 0.30

✓ Positive Operating Cash Flow

✓ PE below industry average

✓ PEG below 1.50

✓ Capacity expansion announced

Investment Thesis

Strong balance sheet.

Efficient capital allocation.

Visible earnings growth.

Major Risks

Commodity price volatility.

Recommendation

Suitable for further research.

------------------------------------------------

Now evaluate five Indian companies using exactly the same format.
```

Notice what changed.

The AI now follows the same report structure for every company.

The analysis becomes easier to compare because each recommendation follows a consistent pattern.

Instead of inventing its own structure, the model has learned yours.

---

# Structured Reasoning

Professional investment decisions involve far more than simply comparing financial ratios.

Experienced analysts follow a repeatable evaluation process.

Instead of asking for recommendations, we provide the AI with that process.

## Example Prompt

```text
Act as a senior equity research analyst following the principles of value investing.

Evaluate Indian listed companies using the following methodology.

Step 1

Screen companies using:

• Market Capitalization above ₹20,000 Crore

• ROCE above 20%

• ROE above 18%

• Debt-to-Equity below 0.50

• Positive Operating Cash Flow

• PE below industry average

• PEG below 1.50

------------------------------------------------

Step 2

Review recent quarterly financial performance.

Analyze:

- Revenue growth
- Profit growth
- EBITDA margins
- Operating cash flow

------------------------------------------------

Step 3

Review the latest earnings conference calls.

Identify management commentary on:

- Capacity expansion
- Capital expenditure
- Demand outlook
- Margin guidance
- Export opportunities
- Future growth plans

------------------------------------------------

Step 4

Evaluate business quality.

Discuss:

- Competitive advantages
- Market leadership
- Capital allocation
- Return on capital
- Management quality

------------------------------------------------

Step 5

Identify major risks.

------------------------------------------------

Step 6

Rank the companies from strongest to weakest.

Provide:

- Investment Thesis
- Financial Strength
- Growth Drivers
- Conference Call Highlights
- Major Risks
- Valuation Opinion
- Confidence Score
```

This prompt does not simply ask for recommendations.

It teaches the AI the decision-making process followed by an experienced value investor.

The response now resembles a professional equity research report rather than a list of stock suggestions.

---

# Comparing the Three Techniques

Each prompting technique builds on the previous one.

## Zero-Shot

The AI answers the question using its existing knowledge.

Fast and useful for general tasks, but often generic.

---

## Few-Shot

Examples teach the expected structure.

Responses become more consistent and easier to compare.

---

## Structured Reasoning

The AI follows a complete evaluation framework.

Instead of producing isolated answers, it performs a systematic analysis before reaching conclusions.

This approach is especially valuable for complex business and technical decisions.

---

# Best Practices

A common mistake is trying to write a perfect prompt on the first attempt.

A better approach is to evolve the prompt gradually.

Start with a simple request.

If the response lacks consistency, provide examples.

If the problem requires analysis, provide the evaluation framework.

Prompt engineering is therefore an iterative process.

Each refinement reduces ambiguity and improves the quality of the response.

---

# Key Takeaways

Prompt engineering is not about discovering secret prompts.

It is about transferring your professional expertise to the AI.

The model does not become smarter.

Instead, your prompts become better at communicating:

- your objectives;
- your evaluation criteria;
- your decision-making process;
- your expectations.

As more relevant context is provided, the AI produces responses that are more structured, more consistent, and significantly more useful.

The quality of the output is often a reflection of the quality of the instructions.


I would make one more improvement
For the live demo, don't stop at the final recommendation.
After the AI produces the research report, ask one final prompt:
Review your own recommendations.

Challenge your assumptions.

Identify where your analysis may be incomplete.

Which recommendations require further due diligence before making an investment decision?

Revise the ranking if necessary.
This demonstrates a very important prompt engineering concept:
AI should not only generate answers—it should also critique and refine them.
That will leave the audience with the impression that prompt engineering is a collaborative, iterative process, not a one-shot interaction.