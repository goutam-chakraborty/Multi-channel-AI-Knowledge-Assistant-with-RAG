# Multi-Channel AI Assistant with RAG (n8n)

One AI assistant that answers customer questions on **website chat, Facebook Messenger and WhatsApp**, grounded in the business's own content.

![Cover](assets/cover.png)

> Self-initiated demonstration project. WhatsApp was built and tested with a test number only.

## What it does

- **One workflow, three channels.** Each channel is normalised into the same message shape, then answered on the channel it came from.
- **Answers from your content.** A PDF saved in Google Drive becomes a Pinecone knowledge base, which the agent searches as a tool.
- **Verified requests.** Header-key authentication for the website, HMAC-SHA256 signature check for Messenger, and n8n's WhatsApp Trigger for WhatsApp.
- **Abuse control.** Redis drops repeated Messenger and WhatsApp deliveries and limits each sender to 15 messages per window.
- **Resilience.** Conversation memory, a backup language model, one agent retry, and a friendly fallback reply if the agent still fails.
- **Reply clean-up.** Links outside an allow list are removed and replies are capped at 1,900 characters.

## Architecture

```mermaid
flowchart LR
    W[Website chat] --> A[Header key check]
    M[Messenger] --> S[Signature check]
    P[WhatsApp] --> T[WhatsApp Trigger]
    A --> N[Normalise input]
    S --> N
    T --> N
    N --> D[De-duplicate and rate limit<br/>Redis]
    D --> G[AI agent<br/>primary and fallback LLM]
    G <--> R[(Redis memory)]
    G <--> V[(Pinecone)]
    G --> C[Clean reply]
    C --> O[Reply on the same channel]

    F[PDF in Google Drive] --> E[Chunk and embed<br/>Gemini] --> V
```

## Workflows

### Chat Assistant

![Chat assistant workflow](assets/workflow-chat-assistant.png)

### Knowledge Sync

![Knowledge sync workflow](assets/workflow-knowledge-sync.png)

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| Language models | OpenRouter (primary and fallback, free-tier models) |
| Embeddings | Google Gemini |
| Vector store | Pinecone |
| Memory, de-duplication, rate limit | Redis |
| Knowledge source | Google Drive (PDF) |
| Channels | Website webhook, Messenger Platform, WhatsApp Business Cloud API |

## Repository layout

```
├── workflows/
│   ├── chat-assistant.json     # the three-channel RAG agent
│   └── knowledge-sync.json     # Drive PDF to Pinecone
├── prompts/system-prompt.md    # system prompt template
├── docs/
│   ├── setup.md                # installation and configuration
│   ├── architecture.md         # node-by-node design
│   └── security.md             # safeguards and known limitations
└── assets/                     # images
```

## Quick start

1. Import both files from `workflows/` into n8n.
2. Create the credentials listed in [docs/setup.md](docs/setup.md).
3. Replace the placeholders (Drive folder ID, verify token, domain, system prompt).
4. Upload your knowledge PDF and check that vectors appear in Pinecone.
5. Activate the chat workflow and test each channel.

The workflow files are sanitised: credentials, account IDs, domains and business details are removed or replaced with placeholders.

## Rights

No licence is granted. The content is published for viewing only; all rights are reserved.
