<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/recount-run/brand/main/logos/recount-logo-light.svg">
  <img src="https://raw.githubusercontent.com/recount-run/brand/main/logos/recount-logo-color.svg" alt="Recount" height="40">
</picture>

**Proof on your own data, before you buy.**

Recount is for SaaS teams whose product acts on a stream of business data: invoice chasing, sales follow-up,
support routing, inventory, scheduling, risk flags, churn alerts. A prospect connects their real data, read-only,
from the tool they use today. Their history is replayed in time order through your product's real logic, in a
sandbox account, and they get a report where every number is backed by their own records. Then it keeps running
on their new data for the live days, and one click turns it into a real account.

- **[Website](https://recount.run)**: free for now, paid plans come later
- **[SDK](https://github.com/recount-run/sdk)**: `npm install @recount/sdk`. Open source under MIT
- **[Engine](https://github.com/recount-run/engine)**: the code that computes every number in a report, every prompt and every guard. Open source under MIT
- **[Docs](https://github.com/recount-run/docs)**: from an empty project to Recount working in your app
- **[Example app](https://github.com/recount-run/example-app)**: a complete working example
- **[Brand](https://github.com/recount-run/brand)**: logo, mark and colors
- **[X](https://x.com/recountdotrun)**: news and updates, @recountdotrun

### How it's kept safe

- **Read-only.** Connectors only make GET requests, only to that connector's own hosts, never to private or local
  addresses, with timeouts, a 25 MB size cap and row caps.
- **Signed both ways.** Every call between Recount and your app is signed with your project secret (HMAC-SHA256,
  5-minute window), and every answer is checked.
- **Never acts for real.** During a recount your product reports what it would have done instead of doing it.
  Outputs not listed in your manifest, or timed outside their batch, are refused.
- **Encrypted at rest.** Raw rows, events, outputs and source keys are stored encrypted (AES-256-GCM).
- **The AI never sees real personal data.** It sees a profile of the tables and a few sample rows with names,
  emails, phones and addresses swapped for made-up values. Every number in a report is computed by code.
- **The buyer stays in control.** They agree to a plain consent text first, pick per field what's sent, masked
  or kept back, and can delete everything at once. Data is deleted at most 30 days after a run ends.
- **You never see the buyer's raw rows,** only counts and the report.

### Roadmap

Planned, not built yet:

- **Our own replay model.** A model trained on millions of real business events, so any export maps onto any product's data model on the first try, with no sample review needed. Trained and run on our own GPUs.
- **What-if replays.** Replay the same history hundreds of times with different settings of your product, and show the buyer the setup that would have earned them the most. Every variation is a full replay, counted from their records.
- **Enterprise live connectors.** Streaming, read-only connections to Salesforce, NetSuite, SAP, Zendesk and Shopify, so a recount can run next to the buyer's real systems for a full quarter instead of 14 days.
- **Runs inside the buyer's cloud.** A Recount runner the buyer deploys in their own AWS, Azure or Google Cloud account, so their data never leaves it. Only the report numbers come out.
- **Independently audited reports.** A SOC 2 Type II audit of Recount and signed reports that a buyer's finance team can check on their own, so a recount can stand in a budget approval.
- **Paid plans.** More prospects a month and bigger data per prospect, for teams that use Recount every week. Free stays.

Recount is run by Recount LLC.

Questions: hello@recount.run · [X](https://x.com/recountdotrun) · [open an issue](https://github.com/recount-run/sdk/issues/new/choose)
