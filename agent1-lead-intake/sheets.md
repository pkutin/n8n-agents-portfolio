# Spreadsheet layout

The agent uses one Google spreadsheet with three sheets. Create them with exactly these names and headers, then share the spreadsheet with the service account as editor.

Example data is in the `sheets` folder:

- `business_profile.example.csv` - the full profile of the demo company. Personal values (recipients, sender address, WhatsApp IDs) are replaced with placeholders.
- `test_requests.csv` - the 30 labelled test requests used for the accuracy figures in the README. All names, addresses, emails and phone numbers are made up.

Import each CSV into the sheet of the same name (File -> Import -> Upload, Import location: Replace current sheet) and untick "Convert text to numbers, dates, and formulas". Otherwise Google Sheets reads a phone number such as `+420 ...` as a formula and shows `#ERROR!`.

## leads

The CRM. One row per request, written by `Agent1 - Process Lead` and updated by `Agent1 - Reply`. Start with the header row only.

| Column | Field | Filled by | Meaning |
|---|---|---|---|
| A | lead_id | Process Lead | `LD-<execution>-<nn>`, unique per lead |
| B | received_at | Process Lead | Time the request arrived, ISO 8601 with offset |
| C | source_channel | adapter | `form`, `email` or `test` |
| D | source_message_id | adapter | Form run ID, email Message-ID or test request ID |
| E | customer_name | adapter | As given by the customer |
| F | customer_email | adapter | Required |
| G | customer_phone | adapter | Optional; invalid values are left empty |
| H | subject | adapter | Email subject, empty for the form |
| I | message | adapter | Request text, quoted history removed |
| J | reply_channel | adapter | Where the reply goes: `email` or `test` (never sent) |
| K | reply_to | adapter | Reply address |
| L | language | model | `cs`, `de`, `en` or `other` |
| M | category | model | `new_job`, `emergency`, `inquiry`, `complaint`, `spam` |
| N | urgency | model | 1-3 |
| O | confidence | model | Self-reported, 0-1 |
| P | reason | model | Why this category and urgency |
| Q | summary | model | One sentence for the staff |
| R | address | model | Address as written by the customer |
| S | preferred_time | model | Requested visit time, original language |
| T | status | workflows / person | See below |
| U | ai_model | Process Lead | Model that classified the request |
| V | processed_at | Process Lead | Time of processing |
| W | error_message | workflows | Check results and errors, `; ` separated |
| X | reply_draft | model / person | Reply text; the reviewer edits it here |
| Y | draft_model | Process Lead | Model that wrote the draft |
| Z | sent_at | Reply | Time the reply was sent |
| AA | draft_edited | Reply | `yes` / `no`: was the draft changed before sending |
| AB | draft_original | Process Lead | Unedited draft, nobody edits this column |
| AC | approved_hash | Reply | SHA-256 fingerprint of the approved reply |

Status values: `draft_ready`, `needs_review`, `approved` (set by a person), `sending`, `sent`, `send_error`, `ai_error`, `spam`. A dropdown with these values in column T is recommended. A row left in `sending` is never resent automatically; a person checks it.

## business_profile

Two columns: `key`, `value`. Everything specific to the business lives here, so a second business needs a new profile, not new workflows. Values are read on every run; changing a cell needs no workflow change.

| Keys | Used for |
|---|---|
| company_name, tagline, address, email, phone_office, phone_emergency_24_7 | Facts for the model and the reply drafts |
| service_area, services, not_offered, office_hours, languages | What the company does and where |
| price_* | The price list. Drafts may quote only these amounts |
| payment, warranty | Facts for the reply drafts |
| type_* | Categories with their definitions and tie-break rules. The part before `:` is the category key |
| urgency_1 ... urgency_3 | Urgency levels |
| reply_rule_01 ... reply_rule_09 | Rules for the reply drafts |
| signature_cs, signature_de, signature_en | Signature added by code, not by the model |
| emergency_advice_cs, emergency_advice_de, emergency_advice_en | First-aid advice for emergency drafts, added by code before the signature, not written by the model |
| reply_from | Sender of customer replies, for example `"Company name" <replies@example.com>`. Must match the SMTP account |
| reply_subject_cs, reply_subject_de, reply_subject_en | Subject for form requests; `{lead_id}` is replaced. Email requests get `Re: <customer subject>` |
| notify_channel | `telegram`, `whatsapp` or `email` |
| notify_telegram_chat_id | Telegram chat ID of the technician, digits only |
| notify_email | Email recipient of alerts, also the fallback channel |
| notify_whatsapp_to | WhatsApp number of the technician, digits only, with country code |
| notify_whatsapp_phone_number_id | Phone Number ID of the sender in WhatsApp Cloud API |
| notify_whatsapp_template, notify_whatsapp_template_lang | Approved template name and its language code |

## test_requests

The labelled test set, read by `Agent1 - Intake-TestSet`.

| Column | Meaning |
|---|---|
| id | `REQ-001` ... `REQ-030` |
| received_at | ISO 8601 with offset |
| channel | Channel the request imitates (`form` or `email`); the adapter always sends it as `test` |
| sender_name, sender_email, sender_phone | Synthetic customer data |
| subject, message | Request text |
| gt_language, gt_type, gt_urgency | Expected answer. Never sent to the model; used to measure accuracy |
| gt_note | Why this is the expected answer, and which trap the request contains |
