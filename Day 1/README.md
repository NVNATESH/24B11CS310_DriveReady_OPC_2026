# Groq-Powered Sweet Crumbs Bakery Assistant

This project uses LangChain with Groq-hosted models to build a simple conversational assistant for **Sweet Crumbs Home Bakery**. It demonstrates:

- A constrained bakery support prompt
- Replies in fewer than 60 words
- A 24-hour order-notice policy
- Eggless cake availability
- A basic prompt-injection guard-score example

The implementation is provided as a Google Colab Jupyter notebook:

- [`Day 1/Task.ipynb`](<./Day 1/Task.ipynb>)

## Features

- Uses `ChatGroq` to answer customer questions
- Keeps the assistant focused on bakery facts and response rules
- Avoids promising guaranteed delivery times
- Returns a polite response when information is unavailable
- Uses the Groq Prompt Guard model to score potentially unsafe text

## Requirements

- Python 3
- Google Colab or a local Jupyter environment
- A Groq API key

The notebook installs the required package:

```bash
pip install langchain_groq
```

The guard example also uses the `groq` package, which is installed as a dependency of `langchain_groq`.

## Setup

### Google Colab

1. Open [`Day 1/Task.ipynb`](<./Day 1/Task.ipynb>) in Google Colab.
2. Open the Colab **Secrets** panel.
3. Create a secret named `GROQ_API_KEY`.
4. Add your Groq API key as the secret value.
5. Run the notebook cells in order.

The notebook loads the key with:

```python
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

> Keep API keys out of source code and do not share notebooks that contain secrets.

### Local Jupyter

Install the package and set the API key in the environment:

```bash
pip install langchain_groq
```

On macOS or Linux:

```bash
export GROQ_API_KEY="your-api-key"
```

On Windows PowerShell:

```powershell
$env:GROQ_API_KEY="your-api-key"
```

Then launch Jupyter and open the notebook:

```bash
jupyter notebook
```

Replace the Colab secret-loading cell with your environment variable setup when running locally.

## Usage

The notebook initializes a Groq chat model:

```python
llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

The `ask()` helper sends a system prompt and customer question to the model:

```python
print(ask("can i get my order tommorrow"))
```

Example response:

```text
We bake each cake to order and require at least 24 hours' notice.
While we will do our best to have it ready for you, we cannot guarantee
a specific delivery time. Let us know the details, and we will confirm
availability—egg-free versions are also offered.
```

## Assistant Rules

The system prompt gives the assistant the following behavior:

- Orders are baked to order
- Customers must give at least 24 hours' notice
- Every cake has an eggless version
- The assistant must not promise delivery times
- Unknown information must be disclosed
- Replies must remain polite and under 60 words

## Prompt Guard Example

The notebook also sends a prompt-injection test message to Meta's Prompt Guard model:

```python
model="meta-llama/llama-prompt-guard-2-22m"
```

The result is a model score representing the likelihood associated with the supplied input. Higher interpretation should be based on the guard model's documented score semantics and a suitable threshold for the application.
