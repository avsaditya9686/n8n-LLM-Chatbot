# LLM Chatbot with Session Memory

An importable n8n workflow that connects an AI agent to OpenRouter and conversation memory.

## What happens to a message?

The chat trigger starts the AI Agent. The OpenRouter node supplies the language model and Simple Memory provides recent chat context. The workflow has no connected email, calendar or database tools.

## Import and test

1. Import `chatbot.json` into an n8n instance with the AI nodes available.
2. Open **OpenRouter Chat Model**, create your own credential in n8n and select an available model. The saved model may no longer be available. Check provider pricing.
3. Open the test chat and send “My test project is Orion.” Then ask “What is my project called?” in the same session.
4. Start a fresh session and verify the previous conversation is absent.

The export is inactive and omits credentials, original workflow identifiers, execution logs and pinned data. Model requests leave n8n. Use non-sensitive test messages. The four-node structure and connections were checked offline. Live responses require an OpenRouter account.

## More projects

[TenderPilot DE](https://github.com/avsaditya9686/Tenderpilot) · [Enterprise RAG Assistant](https://github.com/avsaditya9686/Enterprise-RAG-Assistant) · [StockPulse](https://github.com/avsaditya9686/StockPulse) · [Telecom Customer Churn Prediction](https://github.com/avsaditya9686/Customer-Churn-Prediction) · [Earthquake and Tsunami Analysis](https://github.com/avsaditya9686/Earthquake-Tsunami-Analysis)
