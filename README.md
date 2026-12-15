# WhatsApp lead qualifier for n8n

An n8n workflow where an AI agent answers customers on WhatsApp and, when one asks for a quote, sends a WhatsApp Flow (a form that opens inside the chat) in place of asking ten questions one message at a time. The answers come back to the same workflow, which saves the lead to Airtable with a priority, has the agent confirm the request, and posts hot leads to Slack.

![Five phone screenshots, left to right: a customer asks for a quote on WhatsApp and gets a message with a Request a quote button; the form's three screens (service and timing, property, contact details); the chat again with the submitted form and the agent's confirmation.](images/whatsapp-quote-flow.png)

Everything here runs on n8n, Meta's WhatsApp Cloud API, Airtable and Slack.

The pictures at the top of each screen are optional and not in the JSON here: see [Pictures on the screens](#pictures-on-the-screens-optional).

| File | What it is |
|---|---|
| [`whatsapp-lead-qualifier.json`](whatsapp-lead-qualifier.json) | The workflow. Import it in n8n with **Import from File**. |
| [`quote-request-flow.json`](quote-request-flow.json) | The form, as WhatsApp Flow JSON. Paste it into Meta's Flow editor. |
| [`whatsapp-lead-qualifier-flowkick.json`](whatsapp-lead-qualifier-flowkick.json) | A variant that sends the Flow through Flowkick. See the end of this page. |

## What it does

1. **Incoming WhatsApp message** (WhatsApp Trigger) receives everything sent to your number.
2. **Text or Flow reply** lets through text messages and submitted Flows, and drops the rest.
3. **Lead assistant** (AI Agent, with an OpenRouter chat model and window memory keyed on the customer's number) has one tool, **send_quote_form**: an HTTP Request that sends the Flow through the Cloud API.
4. The customer fills in three screens: the service and when the work should start, the property, their details.
5. The submitted Flow arrives at the same trigger as an `nfm_reply` message with the answers as JSON. The agent confirms the request.
6. **Lead from the answers** sets a priority from the timing (Hot, Warm or Cold), **Save the lead** adds a row to Airtable, and **Tell sales** posts hot leads to Slack.

Things that took a while to get right:

- **The Flow is sent by name.** `flow_name` in the request body finds the Flow in the account of whichever number received the message, so there is no ID to paste into the workflow.
- **No template to get approved.** The Flow goes out as a normal interactive message, which WhatsApp allows within 24 hours of the customer's last message. The customer has just written to you, so the window is always open.
- **No second message after the Flow is sent.** The Flow arrives with its own message and button, so the agent answers `NO_REPLY` and **Anything to say?** drops it.
- **No silence when the agent fails.** The agent's error output goes to **Apologise to the customer**.
- **The agent tries again when asked again.** After three failed sends in one conversation it decided the form could not be sent and stopped calling the tool. One line in the system message fixed that.

## Setup

### 1. A WhatsApp number on your own Meta app

n8n's WhatsApp nodes work through a Meta app that you create. What caught me out:

- **Publish the app.** An unpublished app only receives the dashboard's test webhooks, never real messages.
- **Don't use Meta's test number.** Test accounts answer "This API is not supported for this WhatsApp Business Account" when you create a Flow.
- **The access token on the API Setup page lasts about a day.** Fine for trying this out. For anything you leave running, make a system user token.
- **A number I added on the API Setup page showed as Pending for a few minutes**, then became Connected by itself.

### 2. The Flow

In WhatsApp Manager, switch to the account that holds your number, open **Flows**, and create one named **Quote request** (category: lead generation, no endpoint). Replace the editor's JSON with `quote-request-flow.json`, save and publish.

The services and their starting prices are in that JSON. Edit them there and publish again.

#### Pictures on the screens (optional)

The JSON here has no pictures, to keep it readable. A Flow takes a picture as base64 text inside the JSON: there is no upload button in Meta's editor. PNG or JPEG, 300 KB at most, three per screen at most. A wide, short picture works best: I used 800 by 300 pixels.

This adds one picture to the top of each screen and writes a new file:

```python
import base64, json

flow = json.load(open("quote-request-flow.json"))
pictures = ["screen1.jpg", "screen2.jpg", "screen3.jpg"]  # one per screen, in order

for screen, path in zip(flow["screens"], pictures):
    src = base64.b64encode(open(path, "rb").read()).decode()
    screen["layout"]["children"].insert(0, {"type": "Image", "src": src, "height": 150, "scale-type": "cover"})

json.dump(flow, open("quote-request-flow-with-pictures.json", "w"))
```

The result is too long to paste comfortably, so upload it to your Flow with the Flows API, then publish the Flow again in WhatsApp Manager:

```bash
curl -X POST "https://graph.facebook.com/v25.0/<flow id>/assets" \
  -H "Authorization: Bearer <access token>" \
  -F "file=@quote-request-flow-with-pictures.json;type=application/json" \
  -F "name=flow.json" -F "asset_type=FLOW_JSON"
```

### 3. Airtable

A base with a **Leads** table and these fields: Name, Email, Service, Property type, Postcode, Timing, Details, Priority, Status, WhatsApp number. Property type, Priority and Status can be single selects; the workflow lets Airtable match the values.

There is an example base you can copy: <https://airtable.com/apphd45rysGHWV5fv/shryloHp8q6vBpOna> (**Copy base**).

### 4. The workflow

1. Import `whatsapp-lead-qualifier.json`.
2. Pick your WhatsApp Trigger credential in **Incoming WhatsApp message**, and your WhatsApp credential in **send_quote_form**, **Reply to the customer** and **Apologise to the customer**.
3. Pick your OpenRouter credential in **OpenRouter Chat Model**. The model is `anthropic/claude-haiku-5.5`; any chat model that can call tools will do.
4. Pick your Airtable credential, base and table in **Save the lead**.
5. Pick your Slack credential and a channel in **Tell sales**. The Slack app needs a bot token with `chat:write`, and the bot must be in the channel.
6. Replace the home improvement wording in the agent's system message with your own business.
7. Publish the workflow and send your number "Can I get a quote?".

## If the Flow won't send

`131009 … Parameter "flow_name" is invalid. Please check if the flow associated to this name belongs to your WhatsApp Business Account` means Meta looked for the Flow in a different account from the one you put it in.

On a number with one Messaging account this doesn't happen. I hit it on a number that was linked to three, after connecting it to other services: the Flow had to be in one particular account, and neither the API Setup page nor the health check named the right one. If your number is linked to several accounts, publish the Flow in each until the send works.

## Limits

- The Flow only goes out within 24 hours of the customer's last message.
- Only one workflow per Meta app can have an active WhatsApp Trigger.
- Only text messages and submitted Flows reach the agent. A picture, a voice note or a document gets no reply.
- The memory is n8n's in-process window memory: it is lost when n8n restarts.
- n8n with an AI agent needs more than 1 GB of memory. On a 1 GB machine mine started swapping within a few hours.
- The form's options are fixed in its JSON. Changing a price means editing the Flow and publishing it again.

## The Flowkick variant

Disclosure: I build [Flowkick](https://flowkick.io). `whatsapp-lead-qualifier-flowkick.json` is the same workflow with the agent's tool swapped for Flowkick's MCP server. The difference is in the form: Flowkick's Flow reads the list of services and prices from the Airtable base each time it opens, and saves the lead itself, so nothing in the Flow has to be edited when the base changes. It needs a Flowkick account, which the workflow above does not.

## Licence

MIT. See [LICENSE](LICENSE).
