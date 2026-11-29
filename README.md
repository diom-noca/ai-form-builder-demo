# Build a vendor intake form with a signature

The [AI Form Builder](https://noca.ai/ai-form-builder/) builds a business form from a prompt, including conditional fields and a signature. This demo is that prompt and the [live vendor form](https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea91397fe7b760b542c6c0110de6e581fcad4ccfb2b65) Noca built from it.

## What the demo does

The form asks for the company, the country, and whether a contract is needed. If the answer is yes, it shows a signer name and a signature field. On submit, the visitor downloads the completed record.

Open the live form at https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea91397fe7b760b542c6c0110de6e581fcad4ccfb2b65. Do not use real vendor data.

## Flow

```mermaid
flowchart LR
  start[Company and country] --> need{Contract needed?}
  need -->|No| submit[Download record]
  need -->|Yes| sign[Signer name and signature]
  sign --> submit
```

## Quick start

1. Open the live demo: https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea91397fe7b760b542c6c0110de6e581fcad4ccfb2b65
2. Submit once with no contract, then once with a contract, and confirm the signature appears only the second time.
3. Download the completed record.
4. To rebuild it, paste the prompt below into Noca.
5. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=ai-form-builder-demo).

## The exact prompt

```text
Create a public vendor intake form. Ask for company, country, and whether a contract is needed. If a contract is needed, show a signer name and a signature field. On submit, download the completed form record. No login and no CRM.
```

## How it works

The prompt describes the fields and the condition. Noca builds the form, hides the signature block until a contract is needed, and returns a download on submit. This repository stores the prompt and the product links. It does not imitate the form with a local page. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live form linked in this repo. It is the Noca form built from the prompt. This repository does not reimplement the form.

### When does the signature field appear?

Only when the visitor says a contract is needed. Otherwise the form asks for company and country and does not show the signer name or signature.

### What should happen on submit?

Download the completed form record. A thank-you dialog with only Done is not enough for this demo.

### Can I build this form from Claude or ChatGPT?

Yes, through the Noca MCP Server, using the Builder tools. Do not paste a workspace URL into this repo. Assistant setup is on the Noca MCP Server page.

### Why is there no code that calls Noca?

The published form is the demo. A local HTML form would not show the AI form builder, so this repo keeps the prompt and the live URL once it exists.

### How is this different from the approval demo?

The approval demo routes a purchase request by amount. This demo is a form whose signature fields appear only when a contract is needed.

## Related Noca products

- [AI Form Builder](https://noca.ai/ai-form-builder/)
- [E-Signature](https://noca.ai/e-signature/)
- [Document Generation](https://noca.ai/document-generation/)
- [Approval Workflow](https://noca.ai/approval-workflow/)
- Solution: [Vendor onboarding automation](https://noca.ai/solutions/vendor-onboarding/)
- Customer story: [Latet](https://noca.ai/customers/latet/)
- Comparison: [Noca vs Jotform](https://noca.ai/compare/noca-vs-jotform/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
