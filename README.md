# n8n real estate lead qualifier

n8n workflow that reads lead emails from Spanish real estate portals (Idealista, Fotocasa, Habitaclia), scores each lead with an LLM, stores it in Google Sheets and alerts the team about the best ones.

## What it does

1. Receives the portal enquiry by IMAP.
2. Extracts name, phone, email, property reference, message and portal.
3. Qualifies the lead: intent (buy, rent, sell, other), budget, urgency, score from 0 to 100 and a short summary.
4. Appends one row to a Google Sheet.
5. If the score is 70 or higher, posts the summary to Slack.

## Flow

```
IMAP trigger
  -> Extract Lead Fields (LLM)
  -> Qualify Lead (LLM)
  -> Build CRM Row
  -> Append Lead to Google Sheet
  -> Score At Least Threshold
       true  -> Notify Team in Slack
       false -> end
```

## Requirements

- n8n 1.x with the AI nodes available (Information Extractor, OpenRouter Chat Model). Built against the node versions listed below.
- IMAP credentials for the mailbox that receives the portal emails. Gmail works with an app password.
- OpenRouter API key, or any OpenAI-compatible endpoint if you swap the chat model node.
- Google Sheets OAuth2 credentials.
- Slack credentials. For email alerts, replace the Slack node with a Send Email node.

Node versions: Email Trigger (IMAP) 2.2, Information Extractor 1.2, OpenRouter Chat Model 1, Edit Fields 3.5, Google Sheets 4.7, If 2.4, Slack 2.7.

## Setup

1. Import `workflow.json` in n8n (Workflows, Import from file).
2. Create a Google Sheet with a tab named `Leads` and the header row from the section below.
3. Open each node with a credential and select your own credential.
4. In `Append Lead to Google Sheet`, set the document and the sheet name.
5. In `Notify Team in Slack`, set the channel.
6. In both chat model nodes, set the model ID you want to use. The workflow ships with the placeholder `YOUR_MODEL_ID`.
7. In `Portal Lead Email Trigger`, check the mailbox. To process only portal emails, add custom email rules in the node options, for example `["UNSEEN", ["FROM", "idealista"]]`.
8. Send yourself a test email in the portal format, run the workflow once, then activate it.

## Sheet columns

The Google Sheets node maps fields by header name. Use these headers in row 1:

| Column | Content |
| --- | --- |
| received_at | Time the workflow processed the email |
| portal | Idealista, Fotocasa, Habitaclia or Other |
| name | Lead name |
| phone | Lead phone |
| email | Lead email |
| property_reference | Listing reference |
| message | Lead message |
| intent | buy, rent, sell or other |
| budget | Budget if mentioned |
| urgency | high, medium or low |
| score | 0 to 100 |
| summary | Short summary for the sales team |

## Adapting the qualification

The scoring rules live in the system prompt template of the `Qualify Lead` node (Options, System Prompt Template). Change the score bands to match how your agency prioritises leads. To add an output field, add an attribute in the same node and map it in `Build CRM Row`, then add the column in the sheet.

The extraction prompt is in `Extract Lead Fields`. If a portal changes its email layout, adjust the attribute descriptions there.

## Changing the threshold

Open `Score At Least Threshold` and change the value 70. A lower value sends more alerts.

## Known limitations

- The portal field is inferred by the LLM from the email text. A forwarded email may lose the original sender.
- Emails with attachments or image-only bodies are not handled.
- No duplicate check. The same lead sent by two portals creates two rows.
- The score is a model estimate. Review it against real outcomes before relying on it.
- Personal data goes to the LLM provider you configure. Check that this fits your privacy policy and the contract with your provider.
- If the LLM call fails, the execution stops and the email stays marked as read. Add an error workflow if you need retries.

## About

Built and maintained by [Rebotlution](https://rebotlution.com), an AI agency in Barcelona that builds custom AI agents and process automation.

Contact: info@rebotlution.com

## License

MIT
