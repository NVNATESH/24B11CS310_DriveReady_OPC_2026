# Scoops & Smiles Ice Cream Parlour

A LangChain chatbot exercise using Groq. The notebook starts with a customer-service prompt, evaluates it against a small CSV test set, improves the prompt, then compares responses at a higher temperature.

## Run the notebook

1. Open `Task.ipynb` in Google Colab.
2. Add a Colab secret named `GROQ_API_KEY` containing your Groq API key.
3. Upload `tests.csv` using the Colab Files pane.
4. Run the notebook from top to bottom.

The notebook uses `openai/gpt-oss-20b` at temperature `0.3` for the baseline and improved-prompt tests. The final section switches to temperature `1.0`, runs the tests twice, and compares pass rates and answers. It prints the results when run; actual results depend on the model responses.

## Parlour facts in the prompt

- Flavours: vanilla, chocolate, strawberry, and mango
- Single scoop: Rs 80; double scoop: Rs 140
- Sundae: Rs 180; milkshake: Rs 160
- Waffle cone: Rs 30 extra
- Open daily from 12 noon to 10 pm

The assistant is instructed not to invent information about ingredients, delivery, or availability, and to check with the owner when facts are unknown.

## Tests and agent examples

`tests.csv` contains 10 customer questions and the expected `must_include` text for each. The notebook reports a baseline pass rate and an improved-prompt pass rate; it also checks whether two temperature-1.0 runs differ.

Example parlour jobs:

- Calculate an order total: **plain code**
- Recommend a flavour from customer preferences: **one LLM call**
- Check live stock, confirm an order, and submit it through tools: **agent**
