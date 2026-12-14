# WhatsApp lead qualifier for n8n

An n8n workflow where an AI agent answers customers on WhatsApp and, when one asks for a quote, sends a WhatsApp Flow (a form that opens inside the chat) in place of asking ten questions one message at a time. The submitted answers come back to the same agent, the lead is saved to Airtable with a priority, and hot leads are posted to Slack.

The workflow is one file: [`whatsapp-lead-qualifier.json`](whatsapp-lead-qualifier.json). Import it in n8n with **Import from File**.

Disclosure: I build [Flowkick](https://flowkick.io), the service this workflow calls to send the Flow. Flowkick is in closed beta, so you need an account there to run this as it is. The n8n side (the trigger, the agent, the reply handling and the Slack branch) is plain n8n and is the part worth reading if you are building something similar.

## What it does

1. **Incoming WhatsApp message** (WhatsApp Trigger) receives everything sent to your number.
2. **Text or Flow reply** lets through text messages and submitted Flows, and drops the rest.
3. **Message for the agent** puts the customer's number in front of the text, or hands over a submitted Flow's answers as JSON.
4. **Lead assistant** (AI Agent, with an OpenRouter chat model and window memory keyed on the customer's number) has one tool: Flowkick's MCP server. When the customer wants a quote it calls `send_flow`.
5. The customer fills in the Flow: a service picked from your Airtable base with its starting price, the property, the timing, their details. The Flow saves the lead to Airtable and gives it a priority (Hot, Warm or Cold) from the timing.
6. The submitted Flow arrives at the same trigger as an `nfm_reply` message. The agent confirms the request, and **Hot lead** posts hot ones to Slack with **Tell sales**.

Two small things that took a while to get right:

- **No second message after the Flow is sent.** The Flow arrives with its own message and button, so the agent answers `NO_REPLY` and **Anything to say?** drops it.
- **No silence when the agent fails.** The agent's error output goes to **Apologise to the customer**. Without it, a failed run leaves the customer with no reply at all.

## What you need

- A WhatsApp Business number on your own Meta app, which is how n8n's WhatsApp nodes work.
  - The Meta app must be **published**. An unpublished app only receives the dashboard's test webhooks, not real messages.
  - A number you add yourself on the app's API Setup page stays **Pending** until you register it with one call: `POST /<phone number id>/register` with `{"messaging_product": "whatsapp", "pin": "<6 digits>"}`.
  - Generate the access token after the number exists, with its WhatsApp account ticked, or sends fail with `131005`.
- A Flowkick account connected to the same number, with the "Quote request" Flow added from its library on your own copy of the example Airtable base: <https://airtable.com/apphd45rysGHWV5fv/shryloHp8q6vBpOna> (use **Copy base**).
- The Flow's message approved by WhatsApp. Until then the agent has no Flow to send.
- A Flowkick API key made for n8n.
- An OpenRouter key, or swap the model node for any chat model that can call tools.
- A Slack app with a bot token that has `chat:write`, invited to the channel you post to.

## Setup

1. Import `whatsapp-lead-qualifier.json`.
2. Pick your WhatsApp Trigger credential in **Incoming WhatsApp message**, and your WhatsApp credential in **Reply to the customer** and **Apologise to the customer**.
3. Pick your OpenRouter credential in **OpenRouter Chat Model**. The model is `anthropic/claude-haiku-5.5`; change it if you like.
4. In **Flowkick**, pick a **Bearer Auth** credential holding your Flowkick API key. Paste the key alone, without the word "Bearer".
5. Pick your Slack credential and a channel in **Tell sales**.
6. Replace the home improvement wording in the agent's system message with your own business.
7. Publish the workflow and send your number a WhatsApp message.

## Limits

- Only one workflow per Meta app can have an active WhatsApp Trigger.
- Only text messages and submitted Flows reach the agent. A picture (even with a caption), a voice note or a document gets no reply.
- The memory is n8n's in-process window memory: it is lost when n8n restarts.
- n8n with an AI agent and an MCP client needs more than 1 GB of memory. On a 1 GB machine mine started swapping within a few hours.

## Licence

MIT. See [LICENSE](LICENSE).
