# Security

## Safeguards

- Website requests need a secret header; Messenger requests need a valid signature
- Input is length-capped and the website session ID is pattern-checked
- Duplicate deliveries and message floods are filtered
- The system prompt restricts answers to retrieved content, forbids commitments and tells the model to ignore role-changing instructions
- Outgoing links are filtered against an allow list
- Credentials live in n8n's credential store, except the verify token noted below

## Known limitations

- **Prompt rules are guidance, not enforcement.** A model can still give a wrong answer.
- **Link allow list matches the start of the address only.** A lookalike host such as `example.com.attacker.net` passes, as does any YouTube link. Require a `/`, `?`, `#` or end of string after the host before production use.
- **The verify token is typed into an IF node,** so it is included in workflow exports. Remove it before sharing an export.
- **Website messages have no message ID,** so they are not de-duplicated.
- **The rate limit is per sender.** A website client that changes its session ID gets a new allowance, so also limit by IP in your server proxy.
- **Non-text messages** reach the agent only as a `[non-text message]` marker.
- **Visitor messages are processed by third parties** (the model provider, Google, Pinecone). Say so in your privacy notice, and check the data policy of any free model.
