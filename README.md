# Receipts by Banthropic

AI companies update their policies.

**We keep the receipts.**

Receipts is an independent archive of what AI companies promise, what their products do, and what changes for the people who use them.

When a company fixes a problem, we document that too.

## The Archive

| Case | Company | Question | Status |
|---|---|---|---|
| [0001](cases/0001-claude-desktop-umber-finch/README.md) | Anthropic | [What Did Claude Desktop Send During the Umber Finch Test?](cases/0001-claude-desktop-umber-finch/README.md) | Open. [Anthropic says the test is off and deletion is underway](cases/0001-claude-desktop-umber-finch/README.md#e16). Its [engineering lead apologized and announced audits](cases/0001-claude-desktop-umber-finch/README.md#privacy-response). Did any Umber Finch report affect account access? |
| [0002](cases/0002-openai-codex-model-routing/README.md) | OpenAI | [You Selected GPT-6.3 Astra. Which Model Answered?](cases/0002-openai-codex-model-routing/README.md) | Open. Users report a gap between model labels and test results. We could not verify the serving model or usage deduction for any disputed request. |
| [0003](cases/0003-claude-sift-glistening-summit/README.md) | Anthropic | [What Did Claude’s Other Device Checks Send?](cases/0003-claude-sift-glistening-summit/README.md) | Open. [Anthropic confirms it mistakenly shared titles, page addresses and some mobile location data with Sift](cases/0003-claude-sift-glistening-summit/README.md#sift-disclosure). Did Sift also receive the account ID seen in a Mac request? |
| [0004](cases/0004-claude-research-restrictions/README.md) | Anthropic | [You Paid for Claude. What If It Blocks Your Research?](cases/0004-claude-research-restrictions/README.md) | Open. Opus 5.6 can block pretraining research. Some [API refusals](cases/0004-claude-research-restrictions/README.md#e16) are billable even with zero output. Can another model finish the work? When can customers get a refund? |

## What We Cover

We prioritize cases with public evidence, clear consequences for users and questions that will matter after the news cycle ends. We choose which cases to cover. The number of entries about a company cannot tell you how often its users encounter a problem.

- **Privacy and data collection** — What can an app access? What leaves your device? Who keeps it, and for how long?
- **Model selection and routing** — Which model did you choose? Which one answered? How can you tell if it changed?
- **Account suspensions and appeals** — What happens to paid access and stored work when an account is suspended? Can you appeal?
- **Billing and refunds** — What did you pay for? What were you charged? Did the promised refund arrive?
- **Usage limits and product changes** — What changed in your plan, when did it take effect, and how much notice did you get?
- **Terms and commitments** — What did the company promise? Which version of the terms applied at the time?
- **Data access and service shutdowns** — Can you export your work? What can you recover if a service closes?

## How We Read the Evidence

We ask two questions about each claim. **Who is the source? What does the evidence establish?** A company can confirm a policy while the effect on a particular customer remains unknown.

### Where a claim comes from

| Source | What it tells us |
|---|---|
| Official documentation | What the company published in a policy, product guide, announcement, or formal report. |
| Company statement | What the company or an authorized representative said in response to a question. |
| Employee statement | What an identifiable employee said, attributed to that person. |
| Public source code | How a specific version of the software defines a field or implements a feature. |
| Banthropic research | What we examined or measured ourselves, with the method, results and limits of each check. |
| Third-party research | What outside researchers observed in code, software packages, network traffic, or experiments. |
| Third-party methodology | How a tool or test works and where it can go wrong. |
| User report | What someone says they experienced firsthand. |
| User experiment | A user report that describes the test setup, procedure, and results. |
| Community submission | A question or request for investigation submitted publicly. |
| Secondary reporting | How another publication covered the underlying evidence. |

### What the evidence supports

| Assessment | When we use it |
|---|---|
| Official confirmation | The company explicitly acknowledges the specific fact. A general policy, a personal account from an employee or a reply about a different case cannot confirm what happened to this user. |
| Independent verification | A separate investigation confirms a finding. We identify who checked it, how and under what conditions. |
| Documented observation | A source records what it saw in a particular build, session or test. We describe the conditions and limits of that observation. |
| Inference | A conclusion follows from observations and assumptions. We explain the reasoning, plausible alternatives and what would change the conclusion. |
| Unverified allegation | Someone alleges that something happened, but the available evidence falls short of establishing it. |

These labels apply to individual claims. Five articles citing one experiment still give us one experiment. **Editorial analysis** marks our judgments and recommendations.

### Two examples

- [**0001 · E02**](cases/0001-claude-desktop-umber-finch/README.md#e02) — **Documented observation.** LiteLoaderCC counted 136 fields during an offline experiment. The encrypted block in a live Windows submission was the same size as the test output. Even artificial data produced that size.
- [**0002 · E09**](cases/0002-openai-codex-model-routing/README.md#e09) — **Unverified allegation.** A subscriber suspected model substitution. Across nine model choices on one account, Dubias ranked GPT-5.6 Luna first in 104 of 106 configurations and ModelTrace did so in all 106. Those rankings cannot establish which model answered.

## Reading and Citing a Case

Each case includes a summary, a timeline, an evidence register, open questions, practical steps for users and a record of updates and corrections.

We cite fixed revisions for code and technical reports where available. For pages that change, we record the review date and the details we relied on. We flag statements checked through reporting or a public copy. We report times in UTC +0. We keep the original offset for a source's reporting window and retain dates as given when a source supplies no time. We give the date we retrieved files unless a more precise time is essential to verify a finding.

When citing a case, give its number, title, link and the date you accessed it. For a specific finding, include its evidence ID, such as [**0002 · E02**](cases/0002-openai-codex-model-routing/README.md#e02). IDs stay with their sources as we add new material.

## Corrections and Updates

Companies sometimes get things wrong.

So do we.

We date corrections, identify the original error and explain whether the correction changes our assessment. We log new findings, company responses and changes to earlier sources as updates.

We follow up on refunds, reinstatements, policy reversals, and technical fixes. We record when a company promises a refund and when the customer gets it.

## Contributions and Privacy

We welcome corrections, additional public sources, and responses from the companies we cover.

Contact [@Banthropic](https://x.com/Banthropic) with the case number, the claim in question, and a link to public evidence.

**Please keep your actual receipts.**

Do not send credentials, support tickets, payment records, private correspondence, identity documents, or raw logs. We cannot recover accounts, process refunds, or offer a confidential reporting channel.

## Independence

Banthropic is an independent publication covering the AI industry through reporting, commentary, and satire. We have no affiliation with Anthropic or any other company covered here.

Our satire lives on X.

Our evidence lives here.

## Sources and Rights

Banthropic publishes the original editorial work in this archive. Third-party materials remain subject to their respective rights and licenses. A citation does not imply endorsement by the source.

---

[Banthropic on X](https://x.com/Banthropic)

*Helping you survive the companies trying to save humanity.*
