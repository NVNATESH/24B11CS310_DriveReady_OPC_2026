# Scoops & Smiles Ice Cream Parlour Agent

This notebook builds a LangChain agent for the Scoops & Smiles parlour, based on the menu and business facts in the Day 3 exercise.

## Run the notebook

Open `AI_Agent.ipynb` in Google Colab and run the cells from top to bottom. The first cell installs the dependencies, reads the `GROQ_API_KEY` Colab secret, authenticates with Google, and opens or creates the **Scoops & Smiles Orders** spreadsheet. The secret and Google account authorization must be available before running.

## Parlour menu

- Flavours: vanilla, chocolate, strawberry, and mango
- Single scoop: Rs 80; double scoop: Rs 140
- Sundae: Rs 180; milkshake: Rs 160
- Waffle cone: Rs 30 extra per serving
- Open daily from 12 noon to 10 pm

## What the notebook demonstrates

- `get_price` calculates menu totals; `is_open` checks opening hours.
- `IceCreamOrder` validates the customer name, flavour, menu item, quantity, cone choice, and requested pickup time.
- `with_structured_output` extracts and checks orders from five informal customer messages.
- `log_ice_cream_order` validates a confirmed order, calculates its total, and appends it to the Google Sheet.
- A temporary `tool1` with the description `"does stuff"` demonstrates how a vague tool name/description affects selection; the descriptive `is_open` tool is restored afterward.
- The final agent trace uses `pretty_print()` and counts model and tool calls for one question.

The five extraction examples and expected key fields are asserted in the notebook. The tool-selection result and trace counts depend on the live model response.
