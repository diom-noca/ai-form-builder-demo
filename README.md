# Build a vendor intake form with a signature

The [AI Form Builder](https://noca.ai/ai-form-builder/) builds a business form from a prompt, including conditional fields and a signature. This demo is a vendor intake form that asks for a signer only when a contract is needed.

## What the demo does

The form asks for the company, the country, and whether a contract is needed. If the answer is yes, it shows a signer name and a signature field. On submit, the visitor downloads the completed record.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in. Do not use real vendor data.

## Flow

```mermaid
flowchart LR
  start[Company and country] --> need{Contract needed?}
  need -->|No| submit[Download record]
  need -->|Yes| sign[Signer name and signature]
  sign --> submit
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the form.
3. Submit once with no contract, then once with a contract, and confirm the signature appears only the second time.
4. Download the completed record.
5. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=ai-form-builder-demo).

## The exact prompt

```text
Create a public vendor intake form. Ask for company, country, and whether a contract is needed. If a contract is needed, show a signer name and a signature field. On submit, download the completed form record. No login and no CRM.
```

## How it works

The prompt describes the fields and the condition. Noca builds the form, hides the signature block until a contract is needed, and returns a download on submit. This repository stores the prompt and the product links. It does not imitate the form with a local page. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the form is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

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
