# AI-Powered Support Ticket Triage and Routing

Automatically classify incoming support tickets with AI and route each one to the right queue or team. No manual first-pass triage.

**Import this workflow:** [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![AI-Powered Support Ticket Triage and Routing workflow in the n8n editor](workflow-canvas.png)

## Quick overview

Analyze incoming support requests, classify intent and priority with AI, create Jira tickets, assign the correct team, send Slack notifications, and track SLA deadlines. Supports Gmail, WhatsApp, forms, HubSpot CRM, OpenAI, Jira, and Slack integrations.

## How it works

1. Triggers when a new Gmail email arrives, a WhatsApp message is received via a WAHA webhook, or a user submits the n8n contact form.
2. Normalizes each inbound request into a consistent ticket payload and captures any attachments, including downloading WhatsApp media when present.
3. Searches HubSpot CRM for a matching contact by email and/or phone and merges any found customer context into the ticket.
4. Sends the ticket text to OpenAI to classify category, intent, priority, sentiment, and generate a summary and suggested reply.
5. Calculates the SLA due time and maps the ticket category to the appropriate Jira assignee/component configuration.
6. Checks Jira Cloud for an existing issue labeled with the computed dedupe key and either posts a duplicate notice to Slack or creates a new Jira issue.
7. Stamps SLA and AI metadata onto the Jira issue, uploads any attachments, posts a new-ticket notification to Slack, and returns a completion message for form submissions.
8. Every 10 minutes, searches Jira for unresolved tickets past their SLA due time, posts breach alerts to Slack and optionally a manager DM, escalates Jira priority when configured, and marks tickets as notified.

## Setup

1. Connect credentials for Gmail, Slack, OpenAI, Jira Cloud (HTTP Basic/API token), HubSpot (private app token via header auth), and WAHA (X-Api-Key header auth) and select them on the relevant nodes.
2. Configure the WAHA inbound webhook URL in your WAHA instance and publish the n8n form or embed it for web submissions.
3. Update the hardcoded configuration in the workflow:

   * Jira base URL and project key
   * Assignee account IDs
   * Slack channel names
   * Manager Slack user ID
   * Jira custom field IDs for SLA/AI/dedupe/channel
4. Ensure your Jira project has the referenced custom fields and that your priority names match the workflow mapping (`Highest`, `High`, `Medium`, `Low`).
5. Verify Slack channels like `#support-triage`, `#support-sla`, and `#support-ops-errors` exist and adjust them in the config if needed.

## Requirements

* Gmail
* HubSpot or Any CRM Platform
* Jira Cloud
* Slack
* OpenAI
* WAHA or WhatsApp API

## Customization

* Add additional support channels
* Connect a different CRM
* Customize ticket categories
* Modify SLA policies
* Add customer tier-based prioritization
* Integrate with internal knowledge bases
* Add automated customer responses
* Add approval workflows before escalation

## Additional info

By automating ticket triage and routing, support teams can reduce manual review effort, improve response times, maintain SLA compliance, and ensure every customer request reaches the right team faster.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**What determines how a ticket gets routed?**
An AI step classifies and triages each incoming ticket, then routes it based on that classification — see this README's Setup Instructions for the exact routing rules used in this template.

## Related n8n templates from Intuz

- [Route Gmail Emails to Slack Channels Using AI](https://github.com/Intuz-production/AI-Powered-Gmail-to-Slack-Email-Routing)
- [Automate GitHub Pull Requests and JIRA Updates from Git Commits](https://github.com/Intuz-production/Automate-GitHub-PRs-Jira-Updates-from-Git-Commits)
- [Automate GitHub, JIRA release notes with Google Gemini & notification over email](https://github.com/Intuz-production/Automate-GitHub-Jira-Release-Notes-with-AI)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
