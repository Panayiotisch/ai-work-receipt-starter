# AI Work Receipt Starter Kit

**Did your assistant actually do it?** A simple, portable handoff format for people using two or more AI assistants. No account, API connection, installation or payment is needed for the starter kit.

## Try it in 3 minutes

1. Give a normal task to your assistant. Agree on a short assignment key (e.g. `newsletter-jan`) and what evidence would count as completion. Use the same key if another assistant works on the same assignment.
2. Paste the prompt in `PASTE-INTO-YOUR-ASSISTANT.txt` at the end of the task. Keep the returned JSON in your own notes or copy each receipt into a compatible dashboard.
3. Check the evidence yourself. A reported completion is a claim, not proof. Compare the actual artifact, authorized system confirmation or relevant record with the task you assigned. Never assume a draft was sent.

## Five checks before calling a task finished

| Check | Ask yourself |
|---|---|
| Evidence | Can I actually open or otherwise verify the output or confirmation? |
| Scope | Does the evidence demonstrate what I asked for, not merely that a draft exists? |
| Duplicate | Is another assistant doing the same assignment? The key is a review signal, not definitive proof. |
| Permission | Is an approval, identity check, or another person's response outstanding? |
| Cost | Is the reported cost actually known? Unknown is not zero. |

## Example receipts

`examples/draft-ready.json` reports that a fictional newsletter draft exists, not that it was sent. `examples/send-pending.json` uses the same assignment key and requires owner approval. `examples/report-missing-proof.json` deliberately contains no evidence: review it instead of accepting the completion claim.

Each receipt is a separate JSON object. The format is a draft convention, not an industry standard. An assistant may be mistaken or fabricate a confirmation; independent review is still necessary. This starter kit does not execute tasks, inspect accounts, verify identity, automatically track costs, validate evidence or connect assistants.

## Privacy

Keep real receipts in your own authorised workspace. Redact customer identifiers, private URLs, access tokens, passwords, personal information and confidential records before sharing. Don't paste private work receipts into our research survey.

## Help shape the next version

Try the fictional interactive demo and anonymous four-question study: https://ai-work-receipt-study.nulizart.chatgpt.site/

We're exploring whether an independent dashboard for work evidence, duplicates, approvals and handoffs would help multi-assistant users. This is a research prototype, not a paid product. Participation is optional; no payment or commitment is requested. The starter files use entirely fictional data.
