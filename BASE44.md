# Build Stream inside the existing Klipz page

Implement this change in the existing Base44 project. Inspect the current Klipz preview, full page, wallet flow and server functions first. Preserve Studio, Library, Agent Klip, its pricing, routes, login, data and design. Add one Stream button beside Studio and Library in both views. Reuse one component.

## The whole customer experience

Show one compact panel headed “What story does your product tell?” with the line “Create a cinematic ad in your own ChatGPT.” Show one configured KAS price, access terms, wallet recipient and applicable fees. Use one action, “Pay with Kaspa”. No plans, timers, intake form, copied prompt or new account. Require explicit wallet approval. When payment is verified, open Ivy in the buyer’s own ChatGPT through a verified supported launch route. If navigation fails, show “Open Ivy” with no second charge. Returning entitled users see “Open Ivy” immediately.

## Access comes before checkout

Use a feature flag defaulting to off. A link alone cannot enforce access. Require a working ChatGPT integration that can validate the buyer’s entitlement at the destination, onboarding and voice compatibility verified on a separate buyer account. Never invent an Astra URL, assume plugin availability, or reuse the builder’s account. If the integration needs an initial connection, disclose and complete that before payment. If any prerequisite fails, show “Stream coming soon” and disable payment. Build the working preview and test the states using isolated fixtures. Never mark a fixture as live.

## Backend

- Reuse the existing wallet verifier if it supports a signed, expiring single-use challenge. Bind the verified buyer to a server-issued order and a unique payment destination or unambiguous supported order reference. Keep keys outside the client. Never request seed phrases.
- Store exact amounts in integer sompi. Verify network, order, destination, amount and configured acceptance criteria through trusted backend infrastructure. Reject mismatches. Atomically record each payment output once and grant one entitlement. Retrying the same order returns the same result. Preserve pending orders through reloads. Route ambiguous or late payments to reconciliation without asking for another payment.
- Use a short-lived single-use handoff redeemed server-side and bound to the intended buyer. Validate entitlement again on access. Prevent copied links granting access. Keep secrets, wallet identifiers, story inputs, payment proofs and customer details out of URLs, analytics and prompts. If launch fails after settlement, retain access and show retry and support.
- Keep price, access duration, network, merchant configuration and integration settings server controlled. Do not enable checkout with missing configuration. Do not change other payment flows.

## Storytelling

Use the approved Ivy instructions in SKILL.md through the supported integration. Keep creative input in the buyer’s chat. Never import owner history, personal memories, photos or location. Never send the repository link or owner profile to buyers. No publishing or recording by default.

## Release checks

Verify preview and full page on narrow and wide screens. Test unavailable integration, wallet cancellation, pending reload, wrong network or amount, duplicate callback, two simultaneous buyers, copied links, failed launch, repeat access and revoked access. Confirm the buyer sees no owner identity or private context. Inspect wallet and integration attribution before launch. Verify existing clip scans, Library and Agent Klip still work. Report actual changed files, tests run and any unmet prerequisites. Do not deploy or charge customers during development.
