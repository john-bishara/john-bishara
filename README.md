# Hi, I'm John 👋

**AI Support & Implementation Engineer.** I diagnose and fix the integrations behind support and sales: failing webhooks and APIs, broken n8n workflows, and guarded AI support agents. English C1, German B2, Arabic native.
Background: 3 years of Tier-3 enterprise support for Microsoft customers via Concentrix (Windows Server networking, AD, DNS, VPN), root-causing production issues from logs.

## Projects

| Project | What it shows |
|---|---|
| [Integration Incident Desk](https://github.com/john-bishara/p4-integration-desk) · [live demo](https://john-bishara.github.io/p4-integration-desk/) | "Your webhook stopped working": finds the root cause of failed Stripe/GitHub webhooks and API errors from logs and drafts the customer reply for a person to approve. **91.8% right root cause on 69 held-out cases** (mean of 3 live runs) vs 76.8% for fixed rules; about $0.02 per incident; synthetic benchmark |
| [Inbound Lead Automation (n8n)](https://github.com/john-bishara/p3-lead-automation) | An n8n workflow built not to fail silently: retries, dead-letter replay, idempotent writes, and a signed Slack approval before any reply is sent; scored leads go to HubSpot and Google Sheets. Run live on real HubSpot, Sheets and Slack accounts. **0.96 vs 0.69 for rules on 48 qualified leads** (of 60 synthetic held-out messages) |
| [Guarded Support & Order Agent](https://github.com/john-bishara/p2-support-agent) · [live demo](https://john-bishara.github.io/p2-support-agent/) | EN/DE e-commerce reply drafts grounded in order data, with refund caps, prompt-injection guards and human approval. **30/30 intent vs 0.67 for a template on 30 held-out tickets**, 8/8 injection attempts handled safely, about $0.0004 per ticket |

Each repo has a demo video, a "what is real / what is simulated" table, tests and an evaluation against a no-AI baseline.

Built with Claude Code under my direction: I write the specs, design the tests and evaluations, and own the handover.

**Contact:** [LinkedIn](https://www.linkedin.com/in/john-bishara-00243a284/)
