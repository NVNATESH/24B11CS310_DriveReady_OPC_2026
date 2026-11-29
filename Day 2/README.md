# Frosty Scoops Ice Cream Parlour Chatbot

A simple interactive chatbot built in a Jupyter/Google Colab notebook. It uses the Groq API through the OpenAI Python client to answer questions about an ice cream parlour's menu.

## Features

- Answers menu and price questions using the menu configured in the notebook.
- Keeps recent conversation context during a chat session.
- Replies in English or Telugu to match the customer.
- Directs questions about unlisted details, such as allergens, hours, and delivery, to the owner rather than inventing answers.
- Exits when the customer types `quit`, `exit`, or `bye`.

## Requirements

- Google Colab (the notebook uses `google.colab.userdata`).
- A Groq API key.

## Setup and run

1. Open `Task.ipynb` in Google Colab.
2. In Colab, open **Secrets** and add a secret named `GROQ_API_KEY` with your Groq API key. Enable notebook access for the secret. Do not paste the key into the notebook or commit it to source control.
3. Run the notebook cells from top to bottom. The install cell installs the `openai` package, and the next cell creates the Groq API client.
4. In the last cell, chat with the bot in the input prompt. Type `quit`, `exit`, or `bye` to end the session.

## Customize the parlour

In the last code cell, update the `MENU` dictionary with your actual items and prices. Flavor prices are interpreted as the price for one scoop; sundae and milkshake prices are per serving. Update the `SYSTEM` prompt as well if your menu units or business policies differ.

The current sample menu is:

| Item | Example price |
| --- | ---: |
| Vanilla (one scoop) | ₹60 |
| Chocolate (one scoop) | ₹70 |
| Strawberry (one scoop) | ₹70 |
| Mango (one scoop) | ₹80 |
| Sundae | ₹120 |
| Milkshake | ₹110 |

These are example prices, not confirmed prices for a real parlour. Keep the menu and prompt accurate so the chatbot does not provide misleading information.

