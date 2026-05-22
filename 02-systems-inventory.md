# 02 — Systems Inventory

A picture of what is *actually deployed*, not what is on the architecture slide.

The architecture slide is built by someone who has incentives to make the stack look coherent. The production reality is built by people who needed to ship something on a Tuesday and never came back to clean it up. Both versions are real. The second version is the one you have to scope against.

Run this conversation with whoever maintains the stack day-to-day. That person is rarely the VP of anything. It is the senior marketing operations manager, the Salesforce admin, or the one engineer who got pulled into the GTM stack three years ago and never escaped.

---

## Section 1: The marketing automation platform

- Which platform, which version/edition, which subscription tier? Any features paid for but not used?
- How many active users? How many of those have logged in this month? Last month?
- Who has admin access? Is that list audited? When was it last reviewed?
- Are there sandbox instances? Are they kept in sync with production in any meaningful way?
- When was the last full instance review by anyone with real expertise — internal or external?

**Smell:** if the answer to the last question is "before my time" or "never that I know of," the operating layer is almost certainly the bigger problem. Tooling-only audits in this scenario tend to produce a list of fixes the team cannot prioritize because they have no agreed framework for prioritizing.

## Section 2: The CRM

- Salesforce edition? Enterprise, Unlimited, something else? Any add-ons (CPQ, Marketing Cloud Account Engagement, Sales Cloud Einstein, etc.)?
- How many record types for Lead, Contact, Opportunity, Account? Why?
- How many active validation rules, workflows, process builders, and flows? Has anyone consolidated overlapping automation in the last two years?
- Is duplicate management a real, configured thing, or is it a tab nobody opens?
- What percentage of leads sit in a "new / unassigned / unrouted" state at any given time?

**Smell:** if record-type counts exceed what the business actually distinguishes between (e.g., five Lead record types but only three sales motions), the CRM has been used as a workaround for missing process discipline. Cleaning that up is a quarter of work, not a sprint.

## Section 3: The ABM/intent layer

- Is there a 6sense, Demandbase, ZoomInfo, or other intent/ABM platform in production?
- Which signals are flowing into the CRM or marketing automation platform? Which are sitting in the ABM platform unused?
- Is account scoring or buying-stage data acted on automatically, or surfaced for sales to find on their own?
- Who decides which accounts are "in market"? Sales? Marketing? The vendor's default model?
- When was the last time the target account list was refreshed against the current ICP?

**Smell:** ABM platforms that are deployed but not connected to action are usually the result of one champion buying the tool and then leaving the company. The next person inherited the contract but not the conviction. That is a renewal conversation, not just a config conversation.

## Section 4: The data layer

- Where is the source of truth for accounts? Contacts? Open opportunities? Revenue?
- Is there a data warehouse, reverse-ETL, or CDP between the operational systems and reporting?
- Are field-mapping documents current? Who maintains them?
- What is the data-enrichment vendor? Is enrichment running on a schedule or on demand? Both?
- How does the team currently handle account hierarchy and parent-child relationships? Is it manual? Vendor-supplied? Both, conflicting?

**Smell:** if there is no clear source of truth for accounts vs. revenue, the lifecycle reporting is reconciled by hand each quarter. That reconciliation is somebody's actual job, even though it is not in anybody's title.

## Section 5: Email and deliverability

- Sending domains? Subdomains? Who owns DNS?
- SPF / DKIM / DMARC current and aligned? When was the last deliverability review?
- Engagement-based suppression in place, or is the database sending to its full active count regardless of engagement?
- Last hard-bounce rate and complaint rate by sending domain?
- Any history of being blocklisted or throttled by major providers?

**Smell:** deliverability problems mid-engagement turn every other workstream into a footnote. Get a baseline reading early.

## Section 6: Integrations and middleware

- List every system that writes into Salesforce or the marketing automation platform. Webhooks, Zapier/Workato/Tray, native integrations, custom scripts.
- For each, when was it last reviewed? Does anyone know what it does in detail?
- Are there integrations running on accounts of former employees? On personal API keys?
- Any integrations that fire only on a schedule (cron-style)? When do they run, and what happens if they fail silently?

**Smell:** a marketing automation platform with five or more inbound integrations and no central documentation will produce a "Marketo is broken" feeling once a quarter from the dependency hidden in one of them. Trace the integrations before you propose a campaign architecture change.

## Section 7: Reporting and BI

- Where do leadership-facing reports live? Salesforce dashboards? Tableau? Looker? A weekly Google Slides update?
- Who is on the hook for refreshing those reports? Is it automated, manual, or both?
- How many of the leadership-facing dashboards depend on a single calculated field, formula, or custom report that one person built and nobody else can debug?
- What is the team's monthly "reconcile the numbers" ritual? Is there one? Who runs it?

**Smell:** any leadership report whose math depends on one person without a documented backup is a key-person risk. The fix is rarely technical; it is governance.

---

## What to do with the inventory

You should leave this conversation with a concrete document that has:

1. **A list of every system in production**, with confidence level next to each (the operator's confidence, not yours).
2. **A list of systems paid for but not in real use** — that is often the budget for the work you are about to propose.
3. **A list of integrations, with owners and last-review dates.**
4. **A list of "we will get to it eventually" items the operator has been sitting on.** The interesting scope is almost always in here.

Pair the inventory against the leadership answers from [`01-leadership-alignment.md`](./01-leadership-alignment.md). If leadership thinks the team is doing X and the inventory says Y is the actual deployed reality, you have just found your first proposal slide.

Continue to [`03-data-confidence.md`](./03-data-confidence.md) to learn what the team actually trusts about these systems, regardless of what they say in front of leadership.
