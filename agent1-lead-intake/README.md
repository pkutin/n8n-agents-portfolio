# Agent 1 - Lead intake for a plumbing company (n8n + LLM)

Demo company, synthetic data. Měděná Trubka s.r.o. is a fictional plumbing service in Plzeň, Czech Republic. All requests, names, phone numbers and addresses in this repository are made up.

## Demo video

[![Demo video: lead intake agent for a plumbing company](https://img.youtube.com/vi/r2PHmfWxzS0/maxresdefault.jpg)](https://youtu.be/r2PHmfWxzS0)

A 1:41 walkthrough: a request comes in, the agent classifies it and writes a draft, the technician gets an emergency alert, a person approves the reply and only then is it sent. Narration: synthetic voice (Kokoro TTS).

## What it does

Customers write in Czech, German or English through a web form or by email. For every request the agent:

1. classifies it: new job, emergency, inquiry, complaint or spam; urgency 1-3; language; address; preferred time;
2. writes a reply draft in the customer's language, using only facts from the company profile;
3. saves everything to a Google Sheet that works as a simple CRM;
4. sends an emergency alert to the technician at once (Telegram, WhatsApp or email);
5. sends the reply only after a person has checked and approved it in the sheet.

No reply leaves the system without human approval.

## Highlights

- Measured, not assumed: 96.7% classification accuracy on 30 test requests, 10/10 on a holdout set that was not used for tuning, and a comparison of three models on the same data.
- A person approves every reply, and the system makes sure exactly the approved text is sent, once.
- Security is part of the design: secrets only in credentials, protection against prompt injection, header injection and mail loops, fact checks on every draft, least-privilege access to Google and Meta.
- One core, many channels: web form, email and a test set today; WhatsApp intake is the next adapter. Alerts switch between Telegram, WhatsApp and email with one cell.
- A new business is a new profile in a sheet, not a new workflow.
- Nothing is lost: a failed channel falls back to email, and every failed run is reported.

## Results

Measured on 30 test requests with known answers, plus 10 holdout requests that were not used while tuning the prompt.

| Metric | Result |
|---|---|
| Classification, all three fields correct (category, urgency, language), before tuning | 28/30 (93.3%) |
| Classification, all three fields correct, after tuning | 29/30 (96.7%) |
| Holdout set, all three fields correct, after tuning | 10/10 (100%) |
| Category / urgency / language after tuning | 30/30 / 30/30 / 29/30 |
| Drafts that passed the automatic checks | 25/25 |
| Drafts with a serious error (wrong fact, wrong language, wrong emergency advice) on manual review | 1/25 (test set), 0/9 (holdout) |
| Processing time per email request, including the reply draft | about 13 s |
| Cost per request | classification $0 (free model), reply draft about $0.0003 |
| Requests that needed the paid fallback model for classification | 0% |

The holdout set has only 10 requests, so the 100% should be read as "no errors on new data", not as a precise rate.

Model comparison for classification (30 requests, two runs each, one model per run, no fallback):

| Model | All three fields correct |
|---|---|
| nvidia/nemotron-3-ultra-550b-a55b:free | 59/60 (98.3%) |
| nvidia/nemotron-3.5-super-vl:free | 58/60 (96.7%) |
| openai/gpt-oss-120b (paid) | 55/60 (91.7%) |

The fallback order in the workflow follows this table. The reply draft is written by anthropic/claude-haiku-5.5, chosen in a blind comparison: a Czech reader rated drafts from two models without knowing which model wrote which, and every draft was then checked against the price list.

## How it works

The agent is split into adapters, a core and outputs. A new input channel is a new adapter; the core does not change.

```
Web form  --\
Email IMAP ---> Process Lead (core) ---> leads sheet
Test set  --/          |                     |
                       v                     v
                  Notify (alerts)     Reply (after approval)
                                             |
                                             v
                                       customer email
```

| Workflow | Role |
|---|---|
| Agent1 - Intake-Form | Web form adapter |
| Agent1 - Intake-Email | IMAP adapter: drops auto-replies, bounces and our own mail, cuts quoted history |
| Agent1 - Intake-TestSet | Runs the 30-request test set through the same path as real leads |
| Agent1 - Process Lead | Core: normalise, pre-filter spam, classify, validate, write draft, check draft, save, alert |
| Agent1 - Notify | Channel adapter: Telegram, WhatsApp or email, chosen by one cell in the profile |
| Agent1 - Reply | Every minute: sends approved replies, records the result |
| Agent1 - ErrorAlert | Error workflow for all of the above |

Every adapter passes the same fields to the core (source channel, message ID, time, name, email, phone, subject, message, reply channel, reply address). The core assigns the lead ID.

The models are called with the HTTP Request node, not the built-in model node, because the built-in node cannot pass the OpenRouter `models` fallback list, and n8n's own fallback does not react to OpenRouter rate limits. The HTTP response also contains the model that actually answered and the token usage, which the metrics above are based on.

## Configuration

Everything specific to the business lives in the `business_profile` sheet as key/value rows: services, service area, opening hours, prices, reply rules, signatures, emergency advice, categories, notification channel and recipients. A second business (for example a real estate agency) needs a new profile and a new test set, not a new workflow.

Business rules the agent follows, all taken from the profile:

- Service area: a request from outside the area is marked as such in the classification, and the draft politely says the company does not travel there. Places near the city get the travel rate from the price list (per kilometre).
- Services: the company does plumbing only. A request for other work (for example tiling) gets a polite answer that this is not offered.
- Opening hours and the 24/7 emergency line: both are facts the draft can use. Emergencies get first-aid advice, a call back from a technician and the 24/7 number. The emergency advice is fixed text from the profile, not written by the model: code adds it in the customer's language before the signature. Alerts to the technician go out immediately at any hour; a night mode is listed under Possible extensions.
- Prices: only prices from the price list, copied exactly. Totals the model calculated itself go to a person for review.
- Languages: the reply is in the customer's language (Czech, German or English) and says which languages the company speaks.

In testing, all out-of-area and not-our-service requests were answered correctly.

Switching alerts from Telegram to WhatsApp or email is one cell: `notify_channel`.

## WhatsApp: today and next step

Today WhatsApp is used for emergency alerts to the technician, sent with an approved message template (Meta allows a business to start a WhatsApp chat only with an approved template).

Next step: WhatsApp as a customer channel. Many small businesses in Europe and the US talk to customers in WhatsApp, so this is planned as a new intake adapter:

- the customer writes to the company's WhatsApp number;
- the core classifies the message and writes a draft, as for email;
- after approval the reply goes back to the same WhatsApp chat, as an ordinary message;
- photos are common in plumbing requests (a leak, a broken part): the adapter will store the photo with the lead and pass it to the technician, optionally with a short description from a vision model.

The core already carries `reply_channel` and `reply_to` for every lead, so this adds an adapter and a Reply branch without changing the core. Incoming WhatsApp messages need a public webhook, which means running n8n on a server (see Deployment options).

## Human in the loop

The core never sends a reply. A draft is saved with status `draft_ready`. A person reads it in the sheet, edits it if needed and sets the status to `approved`. `Agent1 - Reply` then sends exactly the approved text.

Why a person stays in the loop, with a real example from testing (lead LD-69-01). The customer asked to replace a dripping tap. The model's draft said:

> Cena výměny baterie začíná od 990 Kč včetně DPH ... Baterii si zajistíte sami, nebo ji můžeme případně zajistit i my.

("Replacing the tap starts at 990 CZK incl. VAT ... You can get the tap yourself, or we can supply it.")

The price list says "from 990 CZK + tap", and the company does not sell taps. The customer would read the price as including the tap, and the offer to supply it is invented. The automatic checks could not catch this: 990 CZK is in the price list, and the promise is not a link or a phone number. The reviewer changed the line to "od 990 Kč + cena baterie" and removed the offer. After this case the prompt got a rule to copy prices exactly as written, and the draft check now flags a price that lost its "+ ..." part.

A second example (lead LD-654-01) led to a rule in code. For a burst pipe, the draft said:

> Okamžitě uzavřete hlavní vodoměr, nejčastěji u vodoměru ...

("Close the main water meter at once, usually by the water meter ...")

The right advice is to close the main water valve ("hlavní uzávěr vody"); a water meter cannot be closed. Earlier runs on similar requests had the right wording, so this was the model varying between runs, and no automatic check could catch it. Since then the model does not write first-aid advice at all. The advice is fixed text in the profile (`emergency_advice_cs`, `_de`, `_en`), and code adds it to every emergency draft before the signature. If the model still writes about valves or water meters, the draft goes to `needs_review`. On the 6 emergency requests from the test and holdout sets, all 6 drafts were ready, each with the fixed advice in the customer's language.

Code checks the facts it can see. A person checks the meaning.

## Security hardening

Secrets and access
- API keys, passwords and tokens are stored only in n8n credentials. Exported workflow files contain no secrets and no account IDs.
- Credentials that call external APIs are limited to one domain each (Allowed HTTP Request Domains): openrouter.ai, graph.facebook.com.
- n8n runs in Docker bound to 127.0.0.1 and is not reachable from the internet.
- Google Sheets access uses a service account with editor rights on one spreadsheet and no project roles.
- WhatsApp uses a Meta system user with the Employee role, limited to one app and one test account, with a token that expires after 60 days. Meta's granular permissions require full access to the messaging account for sending; access to phone number management is not granted.
- Tokens go in HTTP headers, never in URLs.

Model input and output
- The customer's text is passed to the model inside `<customer_message>` tags with the instruction to treat it as data and ignore any instructions in it (prompt injection).
- The model must answer with JSON that matches a strict schema. Category and urgency are checked against the allowed values from the profile; spam with low confidence goes to a person.
- A reply draft is not marked ready if it contains a link, a placeholder like `[date]`, an email address or phone number that is not in the profile or the request, a price that is not in the price list, a price without its "+ ..." part, more than 150 words (not counting the signature and the emergency advice), or, in an emergency draft, advice about valves or water meters written by the model. Such a draft is kept, but the lead goes to `needs_review` with the reason. The signature and the emergency advice are added by code, not by the model.

Sending
- Approved text is frozen with a SHA-256 fingerprint; any edit after approval resets the wait. Status "sending" is written before the email, so a crash never causes a second send.
- The recipient address is checked for spaces, line breaks and `<>,;"`, and the subject is built as one line, so a `Bcc:` header cannot be injected through the customer's address or subject.
- The reply goes only to the address saved with the lead, from the sender in the profile. An address written by the model or the customer is never used.
- Alert recipients come only from the profile. A workflow that calls Notify cannot pass an address.

Email intake
- Mail loop protection: our own messages, auto-replies (`Auto-Submitted`, `Precedence`, `X-Autoreply`, out-of-office subjects in three languages), bounces and no-reply senders never become a lead.
- Quoted history is removed before the model sees the text; the text is limited to 5000 characters.
- A phone value that is a spreadsheet error (for example `#ERROR!`) or has fewer than 6 digits is not passed to alerts; the original value is kept for a person to check.

Reliability
- Temporary Google API errors are retried on read-only steps only. Write steps are not retried, so a retry can never add a duplicate row.
- If Telegram or WhatsApp fails, the alert goes to email with the reason. In testing this covered three real WhatsApp setup errors without losing an alert.
- An error workflow reports any failed run with the workflow, node and a link to the run.

Models and data location
- Demo uses free endpoints with synthetic data only. For a real client: paid models with no prompt logging, provider chosen by data location.
- EU endpoints available for both models; for EU clients enable EU routing or use the provider API directly.
- Models whose only provider sends data to a country without an EU adequacy decision are not used.
- n8n's built-in AI assistant and MCP access are not enabled, so workflow contents are not sent to third parties.

## Data protection (GDPR)

- Stored per lead: name, email, optional phone, address and preferred time if the customer gave them, the message, the classification, the reply draft and the sent reply. Purpose: answering the request and arranging the job.
- Data goes to the model provider for classification and drafting. For a real client this needs a data processing agreement with the provider and a provider in the EU or in a country with an adequacy decision.
- n8n keeps execution data according to its settings. `Agent1 - Reply` does not store successful runs (it runs every minute); the sheet keeps the audit trail (status, send time, fingerprint). Retention periods for the sheet and execution data are set with the client.
- No health or other special category data is expected for a plumbing business; this is one reason a plumbing company, not a clinic, was chosen for the demo.

## Limitations

- Replies are sent by SMTP, which does not set In-Reply-To / References. Gmail still groups the reply with the customer's email by subject; other mail clients may not.
- Mixed-language messages (English text with a Czech greeting) are not classified consistently; the reviewer checks the reply language.
- Model output varies between runs even at temperature 0, so the same request can get a different draft. This is one more reason every draft is reviewed.
- The emergency advice is the same text for every emergency. When the customer has already closed the valve, the advice still asks them to close it; the reviewer can remove that paragraph.
- Email is read once (mark as read + unseen filter); there is no separate duplicate check by Message-ID.
- A customer's answer to our reply arrives as a new lead.
- WhatsApp alerts: the API confirms that a message was accepted, not that it was delivered; delivery status needs a public webhook, which this local setup does not have. Only emergency alerts have an approved template, so other alerts (for example workflow errors) go to email when WhatsApp is the selected channel.
- Email attachments and photos are not processed yet; the text of the message is.
- Free model endpoints can change or disappear at short notice.

## Possible extensions

- Reply in the same email thread through the Gmail API.
- Link a customer's answer to the original lead.
- WhatsApp as a customer channel, including photos (see "WhatsApp: today and next step").
- Alert routing by role (technician, office, owner) and a night mode.
- Reminder to the customer if they do not answer within 24 hours.
- Alert when a lead could not be classified.
- Second configuration for a real estate agency (viewings, rentals, sales).

## Running costs

- Models: classification runs on a free model; the reply draft costs about $0.0003 per request on a paid model. 1,000 requests a month cost about $0.30 in model fees. Other models can be used: running the test set shows their accuracy and cost per request before switching.
- Channels: email and Telegram have no per-message fees. WhatsApp is charged per message by Meta, depending on the country and message type; since October 2026 this also applies to replies to customers.
- Hosting: a local computer is enough for the demo; a business needs a server or n8n Cloud (see Deployment options).

## Deployment options

This demo runs on a local computer, which is enough to build and test it. A business needs it running 24/7:

- Server: n8n in Docker on a VPS (or the client's own server) behind HTTPS. This is also required for incoming WhatsApp messages and delivery statuses, which arrive by webhook.
- n8n Cloud: the same workflows without managing a server, with one change: `Agent1 - Reply` runs every minute, which would use up the Cloud execution quota, so on n8n Cloud it needs a Google Sheets trigger instead (a poll that finds no new data does not count as an execution).
- Models: a hosted API (OpenRouter or the provider directly, with EU endpoints), or a model running on the client's own server when the data must not leave it. A self-hosted model needs suitable hardware and its own accuracy check; the test set in this repository makes that check repeatable on the client's requests.

## Setup

Requirements: self-hosted n8n (Docker), a Google Cloud service account, an OpenRouter API key, an email account with IMAP/SMTP app password, a Telegram bot. WhatsApp Cloud API is optional.

1. Create the spreadsheet with the sheets `leads`, `business_profile`, `test_requests` (headers and import notes are in `sheets.md`, example data in the `sheets` folder) and share it with the service account as editor.
2. Create the n8n credentials: Google Sheets (service account), OpenRouter, IMAP, SMTP, Telegram, and WhatsApp API if used. Set Allowed HTTP Request Domains where available.
3. Import the files from the `workflows` folder in their numbered order: Notify, ErrorAlert, Process Lead, Reply, then the adapters. Then, in each workflow:
   - Google Sheets nodes: replace `SET_SPREADSHEET_ID` with the ID of your spreadsheet;
   - Execute Sub-workflow nodes: replace `SET_NOTIFY_WORKFLOW_ID` or `SET_PROCESS_LEAD_WORKFLOW_ID` with the ID of that workflow (the part after `/workflow/` in its address);
   - select the credentials in every node that shows a credential warning;
   - `Agent1 - Notify`, node SendEmail: set the sender address (the SMTP account);
   - workflow settings: set `Agent1 - ErrorAlert` as the error workflow, except in Notify and ErrorAlert.
4. Fill in `business_profile`, starting from `sheets/business_profile.example.csv`.
5. Publish in the same order (a workflow cannot be published while a workflow it calls is unpublished).
6. Run `Agent1 - Intake-TestSet` to check the setup on the test requests.
