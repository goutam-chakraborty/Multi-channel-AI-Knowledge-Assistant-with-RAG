# Setup

## Prerequisites

- n8n reachable over public HTTPS (Meta cannot call a local-only address)
- Redis
- Pinecone account
- Google Gemini API key
- OpenRouter API key
- Google Drive
- For Messenger: a Facebook Page and a Meta app
- For WhatsApp: a WhatsApp Business Cloud API number (a test number works)

## 1. Create credentials and attach them

| Credential type in n8n | Nodes |
|---|---|
| Google Drive OAuth2 | Watch Knowledge Folder, Download Knowledge PDF |
| Pinecone API | Store in Knowledge Base, Search Website Knowledge |
| Google Gemini (PaLM) API | Gemini Embeddings, Gemini Query Embeddings |
| OpenRouter API | Primary LLM, Fallback LLM |
| Redis | Seen Before?, Count Messages per Sender, Conversation Memory |
| Header Auth | Website Chat Message |
| Crypto (HMAC secret = Meta App Secret) | Compute Signature |
| Query Auth (name `access_token`, value = Page access token) | Send Reply to Messenger, Send Fallback to Messenger |
| WhatsApp OAuth | WhatsApp Chat Message |
| WhatsApp API | WhatsApp Read + Typing, Send Reply to WhatsApp, Send Fallback to WhatsApp |

On the **Compute Signature** node, confirm that the type is SHA256, the encoding is hex and binary file input reads the `data` field.

## 2. Replace placeholders

| Where | Placeholder | Replace with |
|---|---|---|
| Watch Knowledge Folder | `REPLACE_WITH_DRIVE_FOLDER_ID` | Your folder |
| Valid Verify Token? | `REPLACE_WITH_YOUR_VERIFY_TOKEN` | A long random string, also entered in the Meta app |
| Clean Reply | `example.com`, `your-profile`, `your-username` | Your allowed link destinations |
| Too Many Messages and the fallback nodes | `https://example.com/contact` | Your contact page |
| Chat Assistant Agent | `<PLACEHOLDERS>` | See [the prompt template](../prompts/system-prompt.md) |

## 3. Knowledge base

1. Create a Pinecone index named `chat-knowledge`. Its dimension must match the output of the embedding model selected in both Gemini nodes, and both nodes must use the same model.
2. Keep **one** PDF in the watched folder. Each run clears the `website` namespace before inserting, so a second file would replace the first.
3. The trigger watches for **file updates**. After the first upload, edit or upload a new version of the same file. If nothing runs, execute the workflow once by hand.

## 4. Website channel

Call the webhook from your server, not from the browser, so the header key stays secret.

```http
POST https://<your-n8n-host>/webhook/website-chat
<your-header-name>: <your-secret>
Content-Type: application/json

{ "chatInput": "What services do you offer?", "sessionId": "k3J9xQ2mT7vB4nR8wL1pZ6" }
```

- `sessionId`: 20 to 64 characters from `A-Z a-z 0-9 _ -`
- `chatInput`: trimmed to 1,000 characters
- Response: JSON containing `output`

The website's chat window and server proxy are not part of this repository.

## 5. Messenger

1. In the Meta app, set the callback URL to `https://<your-n8n-host>/webhook/messenger-webhook` and enter your verify token.
2. Subscribe the Page to `messages` and `messaging_postbacks`.

## 6. WhatsApp

The WhatsApp Trigger registers its webhook when the workflow is activated. A Meta app allows one WhatsApp webhook, so keep test and production apart.

## 7. Test checklist

- [ ] A question covered by the PDF is answered correctly on each channel
- [ ] A question not covered gets "I don't know" and the contact link
- [ ] A follow-up question uses the earlier context
- [ ] A website call without the header key is refused
- [ ] A Messenger POST with a wrong signature gets 403
- [ ] The 16th quick message from one sender gets the rate-limit reply
- [ ] With both models unavailable, the fallback reply arrives

## Notes

- Free OpenRouter models change or disappear. If a model ID no longer works, pick another one that supports tool calling.
- The exported workflow settings do not keep successful execution data. Set your own error workflow in the workflow settings.
