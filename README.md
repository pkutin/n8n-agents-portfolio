# n8n agents portfolio

Practical AI agents on self-hosted n8n. Each agent is tested on data with known answers, documented, and built with security controls from the start. Every agent has its own folder with exported workflows, test data and a README that covers architecture, results, security hardening and setup.

All company names, people, emails, phone numbers and addresses in this repository are synthetic.

## Agents

- [Agent 1 - Lead intake](agent1-lead-intake/): classifies customer requests in Czech, German and English, drafts replies, logs leads to Google Sheets and alerts the technician about emergencies. A reply is sent only after a person approves it. [Demo video (1:42)](https://youtu.be/r2PHmfWxzS0).

## Agent 1 in numbers

- 96.7% classification accuracy on 30 test requests, 10/10 on a holdout set that was not used for tuning.
- About 13 seconds and about $0.0003 per request.
- No reply leaves the system without human approval.

## Repository layout

```
compose.yml               n8n in Docker, pinned version, bound to localhost
agent1-lead-intake/
  README.md               architecture, results, security, setup
  workflows/              n8n workflows exported as JSON, numbered in import order
  sheets/                 example business profile and test requests (CSV)
  sheets.md               sheet structure and import notes
```

## Run n8n locally

Requirements: Docker with Compose.

```
docker compose up -d
```

Then open http://localhost:5678 and create the owner account. The port is bound to 127.0.0.1, so n8n is not reachable from other machines. The image version is pinned in `compose.yml`: an upgrade is a deliberate change, not a side effect of `docker compose pull`.

Setup for each agent (credentials, spreadsheet, import order) is in the agent's README.

## Security

- No secrets in the repository. API keys and tokens live only in n8n credentials; exported workflows use placeholders such as `SET_SPREADSHEET_ID`.
- Every export is checked for secrets and personal data before commit. The full commit history was checked before the repository was made public.
- Each agent README has a "Security hardening" section.

## License

All rights reserved. The code is shared for portfolio review. If you want to use these workflows, contact me through my GitHub profile.

## Author

Pavlo Kutin. Background in operations management and cybersecurity (SOC, GRC).
