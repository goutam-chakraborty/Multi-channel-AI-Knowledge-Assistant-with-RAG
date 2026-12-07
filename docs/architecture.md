# Architecture

## Knowledge Sync

1. **Watch Knowledge Folder** polls Google Drive every minute for an updated file.
2. **Download Knowledge PDF** fetches it.
3. **Split PDF into Chunks** and **Gemini Embeddings** prepare the vectors.
4. **Store in Knowledge Base** clears the `website` namespace and inserts the new chunks into Pinecone.

## Chat Assistant

### Entry and verification

| Channel | Entry | Check |
|---|---|---|
| Website | Webhook (POST) | Header authentication |
| Messenger | Webhook (GET and POST) | GET: verify token. POST: HMAC-SHA256 of the raw body against `x-hub-signature-256` |
| WhatsApp | WhatsApp Trigger | Handled by the n8n trigger |

Messenger events are acknowledged with `EVENT_RECEIVED` before the agent runs, so Meta is not kept waiting.

### Normalisation

Each entry is tagged with its channel, then **Normalise Input** produces one shape:

```json
{ "source": "...", "chatInput": "...", "sender": "...", "memoryKey": "source:sender", "messageId": "...", "phoneNumberId": "..." }
```

The channel comes from the tag, never from the shape of the request body. Echoes, receipts and emoji reactions are ignored.

### Gatekeeping (Redis)

| Key | Purpose | Expiry |
|---|---|---|
| `seen:<messageId>` | Process each delivery once | 24 hours |
| `rl:<memoryKey>` | Allow up to 15 messages | 10 minutes after the sender's latest message |

### Agent

- Primary and fallback chat models through OpenRouter, maximum 4 iterations
- Redis memory: last 6 interactions, 24-hour TTL, separate for each channel and sender
- One tool: Pinecone search over the `website` namespace
- One retry, then the error output routes a fallback reply to the right channel

### Reply

**Clean Reply** supplies a default if the answer is empty, removes links outside the allow list and caps the length. **Route Reply by Channel** sends it. WhatsApp messages are also marked as read with a typing indicator while the agent works.
