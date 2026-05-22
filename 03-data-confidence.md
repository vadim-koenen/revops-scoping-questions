# 03 — Data Confidence

How much do the people running the business actually trust the numbers they make decisions with?

This is not a question you ask directly. Direct answers are political — nobody tells a stranger "we do not trust our pipeline number." You have to infer it from how the team behaves around the data, what side-channels they use, and what stories they tell each other when the numbers come in.

Where confidence is low, the engagement scope is not really "build a better dashboard." It is "restore the team's ability to make decisions from their own data." That is a different, larger, harder, and more valuable engagement. Get this right at scoping or the proposal will under-price the work.

---

## Section 1: The shadow reports

- Outside of the official dashboards, what spreadsheets are people maintaining by hand to track the same metrics?
- Who maintains them? How often are they updated? Why was that spreadsheet started instead of fixing the official report?
- Has anyone ever proposed deprecating the spreadsheet? What happened?
- If the spreadsheet and the dashboard disagree, which one do people use when reporting up?

**What you are looking for:** every shadow report is a vote of no-confidence in an official system. Count them. The count is the scope.

## Section 2: The numbers people quote vs. the numbers in the system

In conversations during scoping, listen for the moment someone gives you a number off the top of their head: "we did about 200 MQLs last month," "our SAL rate is around 40%," "the demo-request volume is up about 20% quarter over quarter."

Then, separately, pull those same numbers from the system.

- Do the verbally-quoted numbers match the system numbers? Within 10%?
- If not, which direction is the gap? Are people inflating, or are they running on older data?
- When you show the operator the gap, what is the explanation? "The dashboard is wrong" vs. "I was rounding" vs. "we filter that differently in the report" are very different answers and lead to very different proposals.

**What you are looking for:** systematic gaps in one direction. If marketing numbers are always rounded up and sales numbers are always rounded down in conversation, the team is rehearsing a story that the data does not support. That story is the actual problem.

## Section 3: The friction around shared metrics

- When marketing and sales sit in the same room and look at the same lifecycle report, what is the first question that gets asked?
- Is there a recurring meeting where this happens? Who runs it? Who skips it?
- Are there metrics that one team considers "theirs" but the other team considers "compromised"? (e.g., marketing considers MQL count theirs but sales considers it inflated by a lead-source rule they did not approve.)
- Is there a metric both teams use *and* both teams trust? If yes, what is special about that metric?

**What you are looking for:** the metric both teams trust (if any) is the foundation you can build a redesign on. If no such metric exists, the foundation needs to be built first, and that work is the engagement.

## Section 4: How the team handles a number that looks wrong

- When a dashboard shows a number that looks off, what is the first thing the team does?
  - [ ] Open the report and check the filters
  - [ ] Pull the source data manually and recalculate
  - [ ] Slack the person who built the report and ask
  - [ ] Wait for the next refresh and see if it normalizes
  - [ ] Ignore it
- How often does the "ignore it" option get exercised? Honestly?
- When was the last time a number that looked wrong turned out to be correct? What did the team learn from that?

**What you are looking for:** mature data orgs have a fast, documented escalation path for "this looks wrong." Immature ones default to ignoring or Slacking, and the resulting under-investigation builds the next quarter's distrust.

## Section 5: The reporting backlog

- How many requests for new reports or dashboard changes are open right now? Where do they live?
- What is the median age of an open request? Worst case?
- Who triages those requests? Is the triage queue public or invisible?
- When the team decides to build a new report instead of fixing an existing one, what is the reasoning?

**What you are looking for:** a long reporting backlog with no public triage is a symptom of an ops team that has been told "yes" too many times and "the answer is governance, not more reports" not enough. The backlog itself is rarely the work. The lack of a way to say no is.

## Section 6: Attribution and source-of-truth

- Which system holds the source-of-truth for attribution: first-touch, last-touch, multi-touch?
- Is the attribution model written down? Who signed off on it? When?
- Has the model been changed in the last 12 months? Who decided to change it? Was the change announced to the rest of the team or implemented quietly?
- When marketing and finance disagree about marketing-sourced pipeline, what is the reconciliation process?

**What you are looking for:** changed attribution models without organizational sign-off are landmines. So are model decisions made in vendor defaults. Both make every quarterly review feel slightly off without anyone being able to say why.

## Section 7: The honest-answer question

At the end of every data-confidence conversation, ask this exact question:

> If you could trust *one* number in this stack absolutely — pick any number, anywhere — which one would change your job the most?

The answer is the engagement's North Star metric. Build the proposal around restoring confidence in that one number first. Every other workstream is in service of that.

---

## Scoring data confidence (informal)

After the conversations, score each of these on a scale of 1–5:

- [ ] Single source-of-truth exists for the leadership-facing metric: ___ / 5
- [ ] Marketing and sales agree on the definition of that metric: ___ / 5
- [ ] Shadow reports for the same metric do not exist: ___ / 5
- [ ] Reporting backlog has a public triage process: ___ / 5
- [ ] Attribution model is documented and signed off: ___ / 5
- [ ] "This number looks wrong" has a fast resolution path: ___ / 5

A score under 18/30 means the engagement is largely a data-confidence engagement, regardless of what the original RFP said. Price accordingly, or re-scope the proposal to reflect what the work actually is.

Pair this with [`04-scope-traps.md`](./04-scope-traps.md) before quoting. The patterns in that file are how you learn to spot the engagements that score low here and try to hide it.
