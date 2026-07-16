# Lab Guide — Demonstrating Temperature with the OpenAI API

## Lab Objective

In this lab, participants will use the OpenAI API to observe how the `temperature` parameter changes the variability of model responses.

By the end of the lab, participants should be able to:

- configure an OpenAI API key securely;
- call the OpenAI Responses API from Python;
- run the same prompt at different temperature values;
- compare consistency and variation across repeated runs;
- inspect input and output token usage;
- explain what temperature does—and what it does not do.

---

## Estimated Duration

**15–20 minutes**

---

## Prerequisites

Participants need:

- an OpenAI API account with API access and available credits;
- Python 3.10 or later;
- a terminal or command prompt;
- a code editor such as Visual Studio Code, PyCharm, or Cursor;
- internet access.

> ChatGPT subscriptions and OpenAI API billing are managed separately. Having a ChatGPT subscription does not automatically provide API credits.

---

# Part 1 — Create an OpenAI API Key

1. Sign in to the OpenAI Developer Platform.
2. Open the **API Keys** page.
3. Create a new secret key.
4. Copy the key immediately and store it securely.

Official API key page:

<https://platform.openai.com/api-keys>

## API-Key Safety

Never:

- paste the API key into presentation slides;
- commit the key to Git;
- include it directly in Python source code;
- share it in email, chat, or screenshots;
- expose it in browser-side JavaScript.

For this lab, store the key in the `OPENAI_API_KEY` environment variable. The OpenAI Python SDK reads this variable automatically.

---

# Part 2 — Create the Lab Project

Open a terminal and run:

```bash
mkdir openai-temperature-lab
cd openai-temperature-lab
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

## Activate the Virtual Environment

### Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```cmd
.venv\Scripts\activate.bat
```

### macOS or Linux

```bash
source .venv/bin/activate
```

When activated, the terminal normally displays `(.venv)` before the command prompt.

---

# Part 3 — Install the OpenAI Python SDK

Run:

```bash
python -m pip install --upgrade openai
```

Optional verification:

```bash
python -m pip show openai
```

---

# Part 4 — Configure the API Key

Replace `your_api_key_here` with the key created earlier.

## Windows PowerShell — Current Terminal Session

```powershell
$env:OPENAI_API_KEY="your_api_key_here"
```

This setting lasts only for the current PowerShell session.

To confirm that the variable exists without printing the secret:

```powershell
if ($env:OPENAI_API_KEY) {
    Write-Output "OPENAI_API_KEY is configured"
}
```

## Windows — Persistent Environment Variable

```powershell
setx OPENAI_API_KEY "your_api_key_here"
```

Close and reopen the terminal after using `setx`.

## macOS or Linux — Current Terminal Session

```bash
export OPENAI_API_KEY="your_api_key_here"
```

To confirm that the variable exists without displaying the secret:

```bash
if [ -n "$OPENAI_API_KEY" ]; then
  echo "OPENAI_API_KEY is configured"
fi
```

> For a live webinar, configure the key before screen sharing. Do not display the actual key.

---

# Part 5 — Create the Python Program

Create a file named:

```text
temperature_lab.py
```

Add the following code:

```python
import os
import sys
from openai import OpenAI, APIConnectionError, APIStatusError, AuthenticationError


MODEL = os.getenv("OPENAI_MODEL", "gpt-4.1-mini")

PROMPT = """
Generate five product names for an employee expense management application.

Requirements:
- Suitable for enterprise customers
- Professional but modern
- Easy to pronounce
- Maximum two words per name

For each name, provide a one-line explanation.
"""

TEMPERATURES = [0.1, 0.7, 1.3]
RUNS_PER_TEMPERATURE = 2


def validate_environment() -> None:
    """Stop early when the API key has not been configured."""
    if not os.getenv("OPENAI_API_KEY"):
        print(
            "Error: OPENAI_API_KEY is not configured.\n"
            "Set the environment variable and run the program again.",
            file=sys.stderr,
        )
        raise SystemExit(1)


def generate_response(
    client: OpenAI,
    temperature: float,
    run_number: int,
) -> None:
    """Generate and display one response."""
    print("\n" + "=" * 72)
    print(f"Temperature: {temperature} | Run: {run_number}")
    print("=" * 72)

    response = client.responses.create(
        model=MODEL,
        input=PROMPT,
        temperature=temperature,
        max_output_tokens=300,
    )

    print(response.output_text.strip())

    if response.usage:
        print("\nToken usage")
        print(f"  Input tokens:  {response.usage.input_tokens}")
        print(f"  Output tokens: {response.usage.output_tokens}")
        print(f"  Total tokens:  {response.usage.total_tokens}")


def main() -> None:
    validate_environment()
    client = OpenAI()

    print(f"Model: {MODEL}")
    print(f"Runs per temperature: {RUNS_PER_TEMPERATURE}")

    try:
        for temperature in TEMPERATURES:
            for run_number in range(1, RUNS_PER_TEMPERATURE + 1):
                generate_response(client, temperature, run_number)

    except AuthenticationError:
        print(
            "\nAuthentication failed. Check that OPENAI_API_KEY is valid.",
            file=sys.stderr,
        )
        raise SystemExit(1)

    except APIConnectionError:
        print(
            "\nCould not connect to the OpenAI API. Check the network connection.",
            file=sys.stderr,
        )
        raise SystemExit(1)

    except APIStatusError as error:
        print(
            f"\nOpenAI API error: HTTP {error.status_code}\n"
            f"{error.message}",
            file=sys.stderr,
        )
        raise SystemExit(1)


if __name__ == "__main__":
    main()
```

---

# Part 6 — Run the Program

From the project directory, run:

```bash
python temperature_lab.py
```

The program makes six API calls:

- two runs at temperature `0.1`;
- two runs at temperature `0.7`;
- two runs at temperature `1.3`.

The prompt, model, and output-token limit remain unchanged. Only temperature changes.

---

# Part 7 — Observe the Results

Use the following table to record observations.

| Temperature | Run-to-run similarity | Originality | Enterprise suitability | Unexpected results |
|---:|---|---|---|---|
| 0.1 | | | | |
| 0.7 | | | | |
| 1.3 | | | | |

## Expected Pattern

### Temperature 0.1 — Focused

Likely observations:

- safer and more conventional names;
- similar wording or naming patterns;
- less variation between repeated runs;
- greater consistency.

### Temperature 0.7 — Balanced

Likely observations:

- broader variation;
- a mix of conventional and creative names;
- useful balance between predictability and originality.

### Temperature 1.3 — Exploratory

Likely observations:

- more unusual suggestions;
- greater variation between runs;
- occasional names that do not fully satisfy the business requirements.

These are tendencies, not guarantees. Model output remains probabilistic, so even a low-temperature run may differ from another low-temperature run.

---

# Part 8 — Discussion Questions

1. Which temperature produced the most consistent output?
2. Which setting produced the most original names?
3. Did the highest temperature always produce the best names?
4. Did any temperature change the model's underlying knowledge?
5. Which setting would you choose for:
   - code generation;
   - policy summarization;
   - marketing ideation;
   - structured business reports?
6. Why must the same prompt be run more than once?

---

# Part 9 — Key Learning

Temperature controls the degree of randomness used while selecting likely next tokens.

A simplified interpretation is:

- **lower temperature:** more focused and predictable;
- **higher temperature:** more varied and exploratory.

Temperature does **not**:

- add new knowledge;
- make an unclear prompt clear;
- guarantee factual accuracy;
- automatically improve quality;
- replace context, constraints, or validation.

The correct temperature depends on the task.

---

# Optional Exercise 1 — Change the Task

Replace the prompt with a deterministic business task:

```python
PROMPT = """
Summarize the following policy in exactly three bullet points.

Policy:
Employees must submit expense claims within 30 days.
Claims above $500 require manager approval.
Receipts are mandatory for expenses above $25.
"""
```

Run the program again.

## Question

Does high temperature provide meaningful value for a tightly constrained summarization task?

---

# Optional Exercise 2 — Creative Task

Replace the prompt with:

```python
PROMPT = """
Suggest five unusual campaign concepts for launching an enterprise
expense management application.

For each concept, provide:
- campaign name;
- central idea;
- one sample tagline.
"""
```

Run the program again and compare the effect of temperature.

## Question

Does a higher temperature become more useful when the task rewards exploration?

---

# Optional Exercise 3 — Inspect Token Usage

Compare the token counts printed after each response.

Discuss:

- Why are input-token counts similar?
- Why can output-token counts differ?
- Does temperature directly define response length?
- How do repeated experiments affect API cost?

The `max_output_tokens` parameter establishes an upper limit. It does not force the model to use every available token.

---

# Changing the Model

The program reads the model from the optional `OPENAI_MODEL` environment variable.

## Windows PowerShell

```powershell
$env:OPENAI_MODEL="gpt-4.1-mini"
python temperature_lab.py
```

## macOS or Linux

```bash
export OPENAI_MODEL="gpt-4.1-mini"
python temperature_lab.py
```

Use a model available to your OpenAI API project that supports the `temperature` parameter. Model capabilities and supported parameters can change, so verify the current model documentation before the webinar.

---

# Troubleshooting

## `OPENAI_API_KEY is not configured`

The environment variable has not been set in the current terminal.

Configure it and run the program again.

---

## `Authentication failed`

Possible causes:

- incorrect API key;
- deleted or expired key;
- extra spaces or quotation marks;
- terminal was not reopened after using `setx`.

Create a new key when necessary.

---

## `ModuleNotFoundError: No module named 'openai'`

Activate the virtual environment and install the SDK:

```bash
python -m pip install --upgrade openai
```

---

## Model Does Not Support `temperature`

Some models or configurations may restrict sampling parameters.

Use a compatible model and set it through `OPENAI_MODEL`, or update the `MODEL` constant in the code.

Do not silently remove `temperature`, because changing it is the purpose of this lab.

---

## Quota or Billing Error

API access requires an API project with available billing or credits.

Check the OpenAI Platform billing and usage pages.

---

## Rate-Limit Error

Reduce:

```python
RUNS_PER_TEMPERATURE = 1
```

For a webinar, running each setting twice is normally enough to show variability while limiting calls.

---

# Facilitator Runbook

## Before the Webinar

- Create a dedicated project API key.
- Set a small project budget or usage alert.
- Configure the environment variable before screen sharing.
- Test the selected model on the webinar network.
- Run the script once to verify billing and model access.
- Increase the terminal font size.
- Keep one successful output as a backup screenshot.
- Never show the API key.

## During the Demonstration

1. Explain that the model, prompt, and token limit remain fixed.
2. Show the `TEMPERATURES` list.
3. Run the script.
4. Compare repeated runs at the same temperature.
5. Compare outputs across temperature levels.
6. Ask the audience which result is most useful.
7. Reinforce that temperature controls variation, not intelligence.

---

# Recommended Conclusion

> Temperature is not a quality dial. It is a sampling control. Use lower values when consistency matters and higher values when exploration is useful—but always combine it with clear context, constraints, and output requirements.

---

# Official References

- OpenAI Developer Quickstart: <https://developers.openai.com/api/docs/quickstart>
- OpenAI Responses API reference: <https://developers.openai.com/api/reference/resources/responses/methods/create>
- OpenAI API-key safety guidance: <https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety>
- OpenAI API Keys: <https://platform.openai.com/api-keys>