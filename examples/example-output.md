# Example

Labelled sections: `## Agent Brief`, `## Job & Non-Goals`, `## Tools`, `## Autonomy & Approval`, `## Guardrails`, `## Memory & Data`, `## Observability`, `## Handoffs`.

Worked example (fictional): Dapur Nusantara Catering in Shah Alam wants an agent to handle WhatsApp enquiries about menus, minimum order, and available dates. It may read the menu and calendar and draft a reply in BM or English; it may not confirm a booking, quote a discount, or take payment.

| Tool | Purpose | Access | Approval |
|---|---|---|---|
| Menu lookup | Read dishes and packages | Read-only | None |
| Calendar availability | Read open dates | Read-only | None |
| Draft reply | Compose BM/EN response | No send | Human sends |
| Enquiry record | Save a draft enquiry | Write, draft only | Human confirms |

Autonomy: draft-with-approval. Guardrails: no dietary-allergy advice beyond listing ingredients; no discount beyond published packages; escalate complaints and custom requests; if the calendar is unavailable, say so. The agent never sends the message; staff review and send.
