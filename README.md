# Kiosk agent

A Google Colab notebook using LangGraph and SQLite for product lookup, cart updates and checkout.

Open [the notebook](https://colab.research.google.com/github/sameerzz/kiosk_agent_iitm/blob/main/demo/kiosk_agent.ipynb) in Colab. Upload `demo/kiosk.sqlite3` to the runtime under `/content`. The sample database contains four products.

Install the dependencies in a new cell with `%pip install langchain langchain-openai langgraph`. Configure Colab secrets named `OPENAI_API_KEY`, `GOOGLE_API_KEY` and `OPEN_ROUTER_API_KEY` for the key-loading cell. The notebook includes both OpenRouter and OpenAI examples. Model calls may incur charges.
