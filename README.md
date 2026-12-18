# Customer support chatbot

[**Open live demo**](https://sanjai944.github.io/demos/chat/)

Ask questions in the browser using the same 17 FAQ rules as the notebook.

A small Python chatbot that answers common questions for a fictional online shop. It covers 17 topics, including order tracking, returns, payments and warranties.

[**Run the demo in Google Colab**](https://colab.research.google.com/github/SANJAI944/customer-support-chatbot/blob/main/chatbot_project.ipynb) · [View the notebook](chatbot_project.ipynb)

## Try it

1. Open the Colab link and choose **Runtime → Run all**.
2. Look for **29 checks passed** above the chat. Enter a question in the last cell.
3. Type `exit` or `quit` to finish. Run the last cell again to restart.

For a local copy, open `chatbot_project.ipynb` in Jupyter with a Python 3.8+ kernel and run the cells in order. The chatbot uses only the Python standard library.

## Sample conversation

| You | Bot |
| --- | --- |
| Where is my order? | Check the tracking link in your shipping email or open Order History for the latest status. |
| How do I return an item? | Open Order History and select Return within 30 days. Keep the item in its original condition. |
| This warranty expired | The standard warranty lasts one year. Check your receipt and ask support about repair options. |

## How it works

The bot normalizes capitalization and punctuation, then matches whole words and phrases. This keeps `hi` from matching inside `this`. The first matching rule wins, so “Hi, can I cancel my order?” gets cancellation instructions. Unrecognized questions get a prompt to rephrase.

To add a topic, insert its phrases and answer in `rules` before the greetings. Include the topic name as a phrase and add a sample question to `cases`. Rerun the first two code cells to check the change.

## Limits

The bot answers one topic per message and has no conversation memory. All policies are examples. It cannot look up orders, issue refunds or access accounts. Use sample questions without personal information.
