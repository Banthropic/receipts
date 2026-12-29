# Case 0002 — You Selected GPT-6.3 Astra. Which Model Answered?

**Receipts by Banthropic**

| | |
|---|---|
| Company | OpenAI |
| Product | Codex |
| Category | Model routing, subscription usage and transparency |
| Primary reporting period | December 18–28, 2026 |
| Last reviewed | December 29, 2026 |
| Status | **Open. The models serving the disputed requests and the corresponding usage deductions remain unverified.** |

## The short version

A paying Codex user asked for an SVG of a pelican riding a bicycle. For both runs, they entered the same prompt in Codex CLI, selected GPT-6.3 Astra and set reasoning effort to `xhigh`.

**The subscription run recorded 424 reasoning tokens. The API-key run recorded 6,518.** This was one pair of runs. The configurations and input token counts differed, and this version of the CLI reports cumulative thread totals. Those numbers cannot tell us why the results differed or which model drew either bird.

Another [subscriber](#e09) tested 106 configurations across nine model choices on one account. They said the model name in every response matched the request. **Dubias ranked GPT-5.6 Luna first in 104 of 106 configurations. ModelTrace ranked it first in all 106.**

The tools still favored GPT-5.6 Luna when the subscriber chose one of the other eight models. Dubias ranked it first in 94 of those 96 configurations and ModelTrace in all 96. The rankings alone cannot establish which model answered.

OpenAI documents a fallback called [Luna Reserve](#e12) for some subscribers who have exhausted regular usage. We could not verify whether it applied to these requests. The reports also leave deliberate substitution and incorrect usage deductions unproven.

**How can a paying customer verify which model handled a particular request?**

[The drawing comparison](#e06) · [What the client logs](#e02) · [The reported rankings](#e09) · [Our proposal](#a-model-receipt)

---

## 1. What happens when you select a model in Codex?

OpenAI lets Codex users choose a model and adjust its reasoning effort. It recommends GPT-6.3 Astra for demanding work across code, apps and research. That choice can affect how quickly users spend their allowance. [E01](#e01) · [E17](#e17)

To investigate a disputed request, it helps to separate five pieces of information.

| Information | What it tells us |
|---|---|
| Selected model | Which model the user chose |
| Requested model | Which model the client asked the service to use |
| Reported model | Which identifier the service returned, if any |
| Serving model | Which model actually performed the inference |
| Usage charged | How the service accounted for the work |

A client log, a server response and a statistical estimate can each tell a different part of the story.

### Where does the model in the usage log come from?

On December 28, a Plus subscriber reported that every `token_usage_record.model` entry they checked said `gpt-6.3-astra`. They also reported three Dubias rounds with three samples each. GPT-5.6 Luna ranked first in all three rounds. [E11](#e11)

We traced the field through Codex CLI `0.180.0-alpha.5.1`, the release named in the report. All four files below come from commit `60f8337`.

1. The protocol defines `TokenUsageRecord.model` as the model selected for a sampling request. For compaction, it specifies the model selected at the start of the turn. [E02](#e02)
2. In `record_response_token_usage`, the client passes the model identifier from the sampling settings when available. [E22](#e22)
3. In `record_token_usage`, the client writes that value or, if absent, the model stored in the turn metadata. [E21](#e21)

That explains how Astra can appear in the usage log. The field alone cannot identify the model that performed the inference.

### Does Codex check the model reported by the server?

Yes, in a specific code path. When the client receives a `ResponseEvent::ServerModel` event, it can call `maybe_warn_on_server_model_mismatch`. The check compares the reported name with the requested one, ignoring ASCII case. A mismatch can trigger a reroute event and a warning. The handling code guards against repeating the warning. [E22](#e22) · [E23](#e23)

In this build, the warning refers to a specific safety fallback. It does not describe Luna Reserve. We have no evidence that the subscribers in these reports triggered this warning.

The comparison depends on what the server reports. The public client code cannot tell us whether every routing change would produce an event, or which model actually answered a disputed request.

**Evidence — Official documentation · Public source code · User experiment**

- [OpenAI model selection documentation](https://learn.chatgpt.com/docs/models?surface=cli)
- [Codex CLI 0.180.0-alpha.5.1 release](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5.1)
- [Protocol definition](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/protocol/src/protocol.rs) · [Usage record writer](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/state/session.rs)
- [Sampling settings and mismatch check](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/session/mod.rs) · [Server-model event handler](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/session/turn.rs)
- [GitHub issue #71355](https://github.com/openai/codex/issues/71355)

---

## 2. What happened to the pelican?

On December 21, a Codex user published the results of two runs, one through a ChatGPT subscription and one through the OpenAI API. Both used the same user prompt asking for an SVG of a pelican riding a bicycle.

The user ran Codex CLI `0.166.0` on Windows 11, selected `gpt-6.3-astra`, set reasoning effort to `xhigh` and started both runs at approximately the same time.

![In one paired test, Codex CLI reported 424 reasoning tokens for the ChatGPT subscription run and 6,518 for the OpenAI API run. These are cumulative thread totals. The configurations and input token counts differed. Neither the drawings nor the totals identify the model.](assets/pelican-reasoning-tokens.svg)

*Chart by Banthropic using [@wenner’s data from openai/codex#69814](https://github.com/openai/codex/issues/69814) ([E06](#e06)). View the original [ChatGPT subscription drawing](https://github.com/user-attachments/assets/d1b6db64-d9d1-4ce1-b008-293e6909b782) and [OpenAI API drawing](https://github.com/user-attachments/assets/518b9e76-5223-4a53-b5cd-8eca892a6f5f).*

This comparison covers one pair of runs. The configurations and input token counts differed. Codex CLI `0.166.0` reports cumulative totals for each thread, so the counts can span more than one response. [E07](#e07)

**Neither the drawings nor the token counts tell us which model handled either request.**

| Measurement | ChatGPT subscription | OpenAI API |
|---|---:|---:|
| Selected model | GPT-6.3 Astra | GPT-6.3 Astra |
| Reasoning effort | xhigh | xhigh |
| Input tokens (thread total) | 19,648 | 34,152 |
| Reasoning tokens (thread total) | 424 | 6,518 |
| Output tokens (thread total) | 2,200 | 18,039 |
| SVG file size | 4.5 KB | 28.1 KB |
| Elapsed time | 53.90 seconds | 402.48 seconds |
| Tool calls | 0 | 0 |

The API run recorded **15.4 times as many reasoning tokens** in this pair. It also recorded 14,504 more input tokens. The reporter described differences in the bicycle's geometry and the bird's anatomy and included other runs with different clients and settings.

### What makes this comparison useful?

Both runs used the same version of the command-line application, the same user prompt and the same explicit model and reasoning selections.

The report provides reproduction instructions and numerical results that other researchers can examine.

### What limits the comparison?

A contributor in the December 23 discussion pointed out that the API run changed the configuration directory (`CODEX_HOME`) and used a custom provider. The client also warned that it was using fallback model metadata. That warning concerns the client's description of the model. It does not identify a change of serving model.

In the JSON output processor for CLI `0.166.0`, the reported token counts come from cumulative thread usage. Without per-response data, we cannot separate differences in the inputs from differences in the number of underlying requests.

The original reporter also tried a permutation problem and a state-machine task. Both access methods returned the expected answers. These checks tell us that both passed those tasks. They cannot measure performance beyond the pass criteria or explain why the two drawings differed.

**Evidence — User experiment · Third-party research · Public source code**

- [Original experiment and discussion, GitHub issue #69814](https://github.com/openai/codex/issues/69814)
- [Codex CLI 0.166.0 release](https://github.com/openai/codex/releases/tag/rust-v0.166.0)
- [Version-specific JSON output processor](https://github.com/openai/codex/blob/6ff1e1ca3b30fc8b914720681fcf5fe62e95f856/codex-rs/exec/src/event_processor_with_jsonl_output.rs)

---

## 3. Can a model be identified from its answers?

Statistical tests can rank candidates. The ranking depends on which candidates the test knows about and how it compares their answers.

[Dubias](https://github.com/Ikaleio/dubias) asks for sequences of integers and compares patterns in the answers with samples in a reference library. Its documentation cautions that if the serving model is missing from that library, another candidate can still rank first.

[ModelTrace](https://github.com/xqy2006/ModelTrace/blob/9dfc8ae9e6a162b5a7f27e088bf7db7e2ecca6ab/README.md) describes three number-generation challenges. Its scoring procedure can decline to name a model when confidence is insufficient. The authors also flag difficulty distinguishing some closely related candidates.

These are descriptions of the published methods. We could not verify the exact software and reference data that each subscriber used.

Several questions affect how much weight a ranking deserves.

- Which models are represented in the reference library?
- How recently were the reference samples collected?
- Were comparable instructions and reasoning settings used?
- How reliably can the tool distinguish closely related models?
- Could changes in the surrounding service affect the result?

A detector's confidence score describes a result under its assumptions. A score of 99.9% does not mean there is a 99.9% chance that a provider secretly switched models.

### What did users report?

- **December 21 · [#69748](#e04).** A subscriber reported a ModelTrace match to GPT-5.6 Luna. For GPT-6.3 Astra, two of three challenges produced valid results.
- **December 21 · [#69755](#e05).** A Pro subscriber combined three valid samples from sessions configured for GPT-6.3 Astra into one Dubias test. GPT-5.6 Luna ranked first. In a separate comparison with GPT-6.2 Sol selected, the top result agreed with that selection.
- **December 28 · [#71335](#e10).** A user reported a similar ModelTrace result after reverting to an older CLI build.
- **December 28 · [#71355](#e11).** The subscriber discussed in section 1 reported three separate Dubias rounds, each using three samples.

A challenge, a sample and a round measure different things. Adding them together would overstate the number of separate tests.

**Evidence — Third-party methodology · User experiment**

- [Dubias methodology and limitations](https://github.com/Ikaleio/dubias/blob/faad7e4c3a79715b81864e075ca0a0aa17c3681a/README.md)
- [ModelTrace methodology and limitations](https://github.com/xqy2006/ModelTrace/blob/9dfc8ae9e6a162b5a7f27e088bf7db7e2ecca6ab/README.md)
- [ModelTrace report, GitHub issue #69748](https://github.com/openai/codex/issues/69748)
- [Dubias report and separate Sol comparison, GitHub issue #69755](https://github.com/openai/codex/issues/69755)
- [Client rollback report, GitHub issue #71335](https://github.com/openai/codex/issues/71335)
- [Three-round report, GitHub issue #71355](https://github.com/openai/codex/issues/71355)

---

## 4. What did the 106-configuration test find?

On December 27, one subscriber published results for nine model choices, multiple reasoning settings and two service tiers on one account.

We recounted the [published matrix](#e09). Each of its 53 rows pairs a model and a reasoning setting with two results, one for `fast` and one for `default`. That gives 106 configurations. The table counts how often each tool ranked **GPT-5.6 Luna** first.

| Subscriber's selection | Configurations | Dubias ranked GPT-5.6 Luna first | ModelTrace ranked GPT-5.6 Luna first |
|---|---:|---:|---:|
| All nine model choices | 106 | 104 | 106 |
| GPT-5.6 Luna | 10 | 10 | 10 |
| Any of the other eight models | 96 | 94 | 96 |
| GPT-6.3 Astra alone (included in the 96) | 14 | 13 | 14 |

The two exceptions for Dubias were GPT-6.3 Astra at `max` on the `fast` tier and GPT-6.1 Sol at `max` on the `default` tier. Dubias ranked GPT-6 Luna and GPT-5.5 first in those two cases, respectively. GPT-6 Luna and GPT-5.6 Luna are distinct choices in the report.

The reporter said `response.completed.model` matched the requested name in all 106 configurations. They reported that they had used 16% of the weekly allowance when testing began, leaving 84% by that measure.

The report names ModelTrace v6 and Dubias. For a separate three-sample check before the matrix, it lists a December 23 GPT reference bank for ModelTrace and a December 22 bank of 89 models for Dubias. We could not verify which exact versions and data produced every entry.

### Why this report deserves attention

The response labels varied with the subscriber's selection. The detectors returned almost the same top choice across all nine selections and both service tiers. If the rankings reflect a routing change, the pattern on this account would extend beyond GPT-6.3 Astra.

### Why the result requires caution

Both tools analyze related patterns in answers. A shared bias in the tests or their reference data could also produce similar rankings across different models. All 106 configurations came from one account, so the results cannot tell us how common the discrepancy is.

**Do the ten GPT-5.6 Luna matches validate the tools?** A detector that always picked GPT-5.6 Luna would agree with all ten selections of that model, even if it could never tell two models apart.

To test the detectors, we would need comparable answers from several models and independent evidence of which model produced each answer. To resolve the routing question, we would need that evidence for the disputed requests themselves.

**Evidence — User experiment**

- [Full configuration matrix, GitHub issue #71029](https://github.com/openai/codex/issues/71029)

---

## 5. Could OpenAI's documented fallback explain these reports?

OpenAI has a documented feature called **Luna Reserve**.

According to its Help Center, eligible personal Plus and Pro accounts may receive additional access to GPT-5.6 Luna after exhausting their regular usage allowance.

The feature applies to eligible work in ChatGPT and Codex.

OpenAI describes separate regular and reserve allowances. Its instructions tell users of the desktop apps or ChatGPT on the web to look for a reserve notice or moon indicator when regular usage runs out. That guidance does not establish what every CLI user would see.

Several December reports describe circumstances that appear different.

- The author of issue [#69755](https://github.com/openai/codex/issues/69755) reported approximately 4% weekly usage and no visible reserve notice.
- The author of issue [#71029](https://github.com/openai/codex/issues/71029) reported approximately 16% weekly usage when testing began.
- The author of issue [#69123](https://github.com/openai/codex/issues/69123) reported having regular usage remaining and receiving no reserve warning.

We cannot verify those account states. A weekly percentage alone may leave out other limits or eligibility rules.

OpenAI separately describes temporary model restrictions and downgrades in its troubleshooting guide. Neither that guide nor the Reserve article identifies what happened to these particular requests.

**Evidence — Official documentation · User report · User experiment**

- [Luna Reserve in Codex and ChatGPT](https://help.openai.com/en/articles/20001499-luna-reserve-in-codex-and-chatgpt)
- [Troubleshooting model feature access](https://help.openai.com/en/articles/10258669-troubleshooting-model-feature-access)

---

## 6. What has OpenAI said?

Several public statements are relevant to this case. They address different questions.

### November 25 — OpenAI Support discusses usage analytics

At 19:01 UTC +0, OpenAI Support replied to an earlier complaint about GPT-6 Astra and unexpected GPT-5.6 Luna activity. Support said the discrepancy deserved a closer look. It added that the dashboard alone could not establish whether a different model produced the main answer or whether usage was counted incorrectly.

Support asked the user to share examples privately in the existing support conversation.

[OpenAI Support response](https://community.openai.com/t/i-pay-200-month-for-gpt-6-astra-why-does-openais-own-usage-dashboard-show-extensive-gpt-5-6-luna-activity/1414487/11) · [Forum timestamp for post 11](https://community.openai.com/t/1414487/11.json)

### December 21 — Thibault Sottiaux addresses model quality

At 08:01 UTC +0, Thibault Sottiaux, whom OpenAI identifies as the head of Codex, responded to a question about whether GPT-6.3 Astra had been weakened. He denied it and said post-launch infrastructure improvements had left reasoning effort and capabilities unchanged.

We checked a public copy and a quotation in a GitHub issue. Both refer to the same reply. It addresses the model's general capabilities and leaves the routing of individual requests open.

[Original X post](https://x.com/thsottiaux/status/2134922280706945312) · [Public copy](https://www.nitter.cf/thsottiaux/status/2134922280706945312) · [Quotation in issue #70077](https://github.com/openai/codex/issues/70077) · [OpenAI profile](https://forum.openai.com/public/events/codex-is-for-everyone-why-codex-matters-beyond-code-fa40puy7wi)

### December 22 — OpenAI Support discusses an SVG complaint

At 14:47 UTC +0, OpenAI Support replied to a separate ChatGPT complaint about an SVG drawing. Support said the screenshot showed GPT-6.3 Astra Pro selected. The representative said they could not verify from that screenshot which model handled the request and cautioned against inferring a routing change from the drawing's quality alone.

[OpenAI Support response](https://community.openai.com/t/feedback-on-gpt-6-3-astra-experience/1444569/2) · [Forum timestamp for post 2](https://community.openai.com/t/1444569/2.json)

### Where does that leave the December reports?

Neither support reply addresses the Codex experiments in this case. As of December 29, we had found no public explanation from OpenAI that reconciles the specific rankings, response labels and usage records reviewed here.

**Evidence — Company statement · Employee statement · User report**

---

## 7. Were subscribers charged for a different model?

### What do the published rates tell us?

OpenAI's rate card listed these standard-speed credit rates for Plus, Pro and Business when we checked on December 28, 2026.

| Credits per million tokens | GPT-6.3 Astra | GPT-5.6 Luna | Ratio |
|---|---:|---:|---:|
| Uncached input | 200 | 5 | 40× |
| Cached input | 10 | 0.5 | 20× |
| Output | 1,000 | 30 | 33.3× |

[OpenAI credit rate card](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)

The 40× ratio compares the published prices for equal amounts of uncached input. It cannot tell a subscriber how much, if anything, they lost. That would require records linking the model served and the usage deducted for the same request. Included plan usage, purchased credits and API bills each require separate checks.

### Why did two usage charts disagree?

A Pro subscriber [posted the comparison](#e18) on December 21 at 17:13 UTC +0. Both views cover December 15–21 in the source's reporting window (UTC +0).

| Analytics view | Reported observation |
|---|---|
| Messages by model | 1,354 of 2,572 turns attributed to GPT-5.6 Luna |
| Usage history by model | GPT-5.6 Luna absent from the attribution breakdown |

The reporter examined responses cached by the desktop app. The usage view did show a small entry for **GPT-6 Luna**, a different model from **GPT-5.6 Luna**. In a separate plan-history view, the period labeled December 18–19 carried an incomplete-data warning.

The reporter also disclosed that some activity passed through a third-party proxy, including subagent requests redirected locally to another provider. They identified those requests separately. We cannot reconstruct the full account history.

**1,354 out of 2,572 is 52.64% of turns.** A turn count cannot tell us what percentage of a plan allowance the turns consumed. Background work and subagent activity further complicate comparisons.

The subscriber questioned the deduction from their included allowance. They reported finding no purchased-credit consumption events in the period.

[Detailed analytics report, GitHub issue #69875](https://github.com/openai/codex/issues/69875) · [OpenAI subagent documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents)

### What would establish incorrect usage accounting?

A persuasive investigation would connect the following information for the same disputed request.

1. The model selected by the subscriber.
2. The model requested by the client.
3. The identifier the service reported.
4. The model that performed the inference.
5. Any fallback or restriction applied.
6. The usage attributed to that work and the applicable rate or allowance deduction.

The public evidence reviewed so far does not complete that chain.

**Incorrect usage deductions and unauthorized charges remain unverified.**

**Evidence — Official documentation · User report**

---

## 8. What remains unanswered?

### Model selection

- Under what circumstances can a request explicitly configured for GPT-6.3 Astra be handled by another model?
- Which of those circumstances are disclosed to the user?
- Can subscribers require a request to fail if their selected model is unavailable?

### Model reporting

- Does the model identifier returned with a completed response always identify the model that performed the inference?
- Which client-side fields represent the user's selection?
- Which fields, if any, independently identify the serving model?

### Fallback and account restrictions

- Can a fallback occur while a subscriber still has regular usage available?
- How are temporary restrictions communicated?
- Can an affected subscriber obtain an explanation and request a review?

### Usage accounting

- If a request is handled by a different model, which model determines the usage deduction?
- How are background operations and subagent requests distinguished from the main response?
- Can subscribers reconcile individual requests with their reported usage?

### Scope and remedies

- Has OpenAI investigated the December fingerprinting reports?
- Has it identified any routing, reporting or accounting errors?
- If errors occurred, how many accounts were affected?
- Would affected users receive restored usage, credits or refunds?

These are questions for further investigation. Their inclusion does not imply that the underlying conduct occurred.

---

## 9. What can users do?

If you suspect that Codex is behaving differently from the model you selected, start by preserving the circumstances of the affected session.

### Record the relevant details

| Information | Example |
|---|---|
| Application | Codex CLI or Desktop |
| Version | Exact application build |
| Subscription | Plus or Pro |
| Selected model | GPT-6.3 Astra |
| Reasoning effort | High or Extra High |
| Service tier | Standard or Fast |
| Date and time | Include a UTC offset |
| Usage status | Remaining allowance and reset information |
| Notifications | Reserve, capacity or restriction notices |
| Observed behavior | A specific, reproducible description |

### Check for documented explanations

Review the account's usage information, available model options and any applicable fallback notices.

If the workflow uses multiple agents, check whether individual agents have separate model configurations.

### Keep comparisons meaningful

When comparing outputs, use a task with a result you can evaluate.

Repeat the comparison under similar conditions and record differences in configuration, input, tools and reasoning settings.

A single disappointing answer provides limited information about the identity of the model behind it.

### Protect your account and your work

Avoid publishing raw session logs, authentication credentials, private prompts, proprietary source code or account identifiers.

Third-party testing services may receive the information submitted to them. Review their data-handling practices before using them.

You should not need to expose confidential work to investigate a subscription issue.

### Contact OpenAI

Use OpenAI's official support channel and provide relevant session references privately.

Ask for clarification about the model that handled the request, any applicable fallback and the usage attributed to it.

[Contact OpenAI Support](https://help.openai.com/en/articles/6614161-how-can-i-contact-support) · [Usage and credit documentation](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)

---

## 10. Our assessment

*Editorial analysis*

AI services present an unusual consumer problem.

A customer can select a more capable model, spend more of a subscription allowance and wait considerably longer for an answer.

The answer itself may provide very little reliable information about which model produced it.

Even a highly capable model can draw a terrible bicycle.

Even a smaller model can solve a difficult programming problem.

Customers should be able to resolve a question about service delivery without conducting a statistical investigation into the behavior of an AI system.

We believe providers offering model-specific access should make a basic record available for each completed request.

### A model receipt

| Field | Purpose |
|---|---|
| Selected model | What the customer chose |
| Requested model | Which model the client asked for |
| Reported model | Which identifier the service returned |
| Serving model | Which model handled the main request |
| Applied reasoning setting | Which reasoning configuration was used |
| Fallback | Whether the service changed models |
| Reason for fallback | A meaningful explanation of the change |
| Usage deducted | How much allowance or credit was consumed |
| Background activity | Separately attributable automated work |

A provider could make this information available privately to the account holder without publishing proprietary model weights or disclosing sensitive infrastructure details.

Such a record would still depend on the provider's reporting. Independent audits and verifiable service records could provide additional assurance.

It would also give customers something concrete to reference when disputing a usage deduction.

The principle is simple.

**The model picker tells you what you ordered.**

**The receipt should tell you what you got.**

---

## 11. Timeline

Times use UTC +0. GitHub times refer to the publication or closure of an issue, or to the posting of a comment. They do not establish when a change in service began.

| Date | Development | Source |
|---|---|---|
| Nov 25, 2026, 19:01 | OpenAI Support says the dashboard alone cannot establish a model switch or a usage error in an earlier Astra complaint. | [E14](#e14) |
| Around Dec 14 | A subscriber later dates a perceived decline in quality to this period. | [E04](#e04) |
| Dec 18, 11:35 | A user alleges routing and allowance discrepancies involving multiple Astra models. | [E03](#e03) |
| Dec 21, 05:53 | A subscriber reports ModelTrace results. | [E04](#e04) |
| Dec 21, 06:23 | A Pro subscriber reports a combined Dubias result from three samples. | [E05](#e05) |
| Dec 21, 08:01 | Sottiaux addresses a question about the capabilities of GPT-6.3 Astra. | [E15](#e15) |
| Dec 21, 11:58 | A subscriber posts the paired subscription and API drawing comparison. | [E06](#e06) |
| Dec 21, 17:13 | A Pro subscriber reports different model breakdowns in two usage views. | [E18](#e18) |
| Dec 22, 14:47 | In a separate ChatGPT case, OpenAI Support says it cannot identify the serving model from a screenshot of the selection. | [E16](#e16) |
| Dec 23, 00:25 | A contributor identifies differences between the two drawing configurations. | [E06](#e06) |
| Dec 27, 02:50 | A subscriber posts rankings across 106 configurations on one account. | [E09](#e09) |
| Dec 27, 06:11 | Issue #69755 closes without a public technical resolution in the thread. | [E05](#e05) |
| Dec 28, 08:10 | A user reports that the discrepancy persisted after a CLI rollback. | [E10](#e10) |
| Dec 28, 09:40 | Another subscriber reports three Dubias rounds. The issue closes at 09:49. | [E11](#e11) |

A closed issue tells us the status of a GitHub submission. It cannot establish that the behavior ended. Its cause and reach remain unknown.

---

## 12. Evidence register

[How we classify sources and assess claims](../../README.md#how-we-read-the-evidence)

First reviewed December 28, 2026. Updated December 29. Times use UTC +0. We cite the client code at `60f8337` for `0.180.0-alpha.5.1` and `6ff1e1c` for `0.166.0`. The rates in section 7 are dated December 28.

| ID | Source | Source type | What it supports and where it stops |
|---|---|---|---|
| <a name="e01"></a>E01 | [OpenAI, Codex model selection](https://learn.chatgpt.com/docs/models?surface=cli) | Official documentation | Available controls and recommendations. No account-specific routing history. |
| <a name="e02"></a>E02 | [OpenAI, Codex protocol](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/protocol/src/protocol.rs) | Public source code | `0.180.0-alpha.5.1` · Definition of `TokenUsageRecord.model`. See E21–E23 for implementation. |
| <a name="e03"></a>E03 | [Issue #69123](https://github.com/openai/codex/issues/69123) | User report | Dec 18 · Claims about model substitution and plan usage lack verified serving records. |
| <a name="e04"></a>E04 | [Issue #69748](https://github.com/openai/codex/issues/69748) | User experiment | Dec 21 · Two of three ModelTrace challenges were valid for Astra. Exact detector build unverified. |
| <a name="e05"></a>E05 | [Issue #69755](https://github.com/openai/codex/issues/69755) | User experiment | Dec 21 · One combined result from three samples and a separate Sol comparison. No verified model identities. |
| <a name="e06"></a>E06 | [Issue #69814 and discussion](https://github.com/openai/codex/issues/69814) | User experiment · Third-party research | Dec 21 and 23 · Paired drawing test and critique. Several configuration differences. |
| <a name="e07"></a>E07 | [OpenAI, JSON output processor](https://github.com/openai/codex/blob/6ff1e1ca3b30fc8b914720681fcf5fe62e95f856/codex-rs/exec/src/event_processor_with_jsonl_output.rs) | Public source code | `0.166.0` · Cumulative thread totals. No per-inference breakdown in those totals. |
| <a name="e08"></a>E08 | [Dubias, method and limitations](https://github.com/Ikaleio/dubias/blob/faad7e4c3a79715b81864e075ca0a0aa17c3681a/README.md) | Third-party methodology | `faad7e4` · Ranks candidates in its library. A missing model can yield a misleading match. |
| <a name="e09"></a>E09 | [Issue #71029](https://github.com/openai/codex/issues/71029) | User experiment | Dec 27 · Nine model choices on one account. Dubias ranked GPT-5.6 Luna first in 104 of 106 configurations and ModelTrace in all 106. No independent serving records. |
| <a name="e10"></a>E10 | [Issue #71335](https://github.com/openai/codex/issues/71335) | User experiment | Dec 28 · A CLI rollback cannot isolate every variable. Exact ModelTrace build unverified. |
| <a name="e11"></a>E11 | [Issue #71355](https://github.com/openai/codex/issues/71355) | User experiment | Dec 28 · Three rounds of three samples and a client log. No independent serving records. |
| <a name="e12"></a>E12 | [OpenAI, Luna Reserve](https://help.openai.com/en/articles/20001499-luna-reserve-in-codex-and-chatgpt) | Official documentation | Eligibility, limits and indicators for supported apps. No evidence of activation for these users. |
| <a name="e13"></a>E13 | [OpenAI, model access troubleshooting](https://help.openai.com/en/articles/10258669-troubleshooting-model-feature-access) | Official documentation | Possible restrictions and downgrades. No account-level finding. |
| <a name="e14"></a>E14 | [OpenAI Support, November reply](https://community.openai.com/t/i-pay-200-month-for-gpt-6-astra-why-does-openais-own-usage-dashboard-show-extensive-gpt-5-6-luna-activity/1414487/11) | Company statement | Nov 25, 19:01 UTC +0 · Support says the dashboard alone cannot establish a model switch or a usage error. Earlier GPT-6 Astra complaint. |
| <a name="e15"></a>E15 | [Thibault Sottiaux, X reply](https://x.com/thsottiaux/status/2134922280706945312) | Employee statement | Dec 21, 08:01 UTC +0 · General model quality. Checked via the public copy below and E27. |
| <a name="e16"></a>E16 | [OpenAI Support, December reply](https://community.openai.com/t/feedback-on-gpt-6-3-astra-experience/1444569/2) | Company statement | Dec 22, 14:47 UTC +0 · Support could see the selection but could not verify the serving model from the screenshot. Separate ChatGPT case. |
| <a name="e17"></a>E17 | [OpenAI, credit rate card](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business) | Official documentation | Standard-speed rates at review. No record of deductions for individual requests. |
| <a name="e18"></a>E18 | [Issue #69875](https://github.com/openai/codex/issues/69875) | User report | Dec 21, 17:13 UTC +0 · Turn counts and usage percentages for Dec 15–21 (UTC +0). Proxy activity and a warning in a separate plan-history view. |
| <a name="e19"></a>E19 | [OpenAI, subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Official documentation | Agents can have their own settings. Cannot allocate usage in this case. |
| <a name="e20"></a>E20 | [OpenAI, contacting support](https://help.openai.com/en/articles/6614161-how-can-i-contact-support) | Official documentation | Support channels and useful details for a request. No guarantee of a particular outcome. |
| <a name="e21"></a>E21 | [OpenAI, `state/session.rs`](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/state/session.rs) | Public source code | `record_token_usage` writes the supplied model or the turn model. Client-side data. |
| <a name="e22"></a>E22 | [OpenAI, `session/mod.rs`](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/session/mod.rs) | Public source code | Sampling settings and the mismatch warning. The check relies on the server's identifier. |
| <a name="e23"></a>E23 | [OpenAI, `session/turn.rs`](https://github.com/openai/codex/blob/60f833706f78dd3b923817d27484e6c6b1d79684/codex-rs/core/src/session/turn.rs) | Public source code | Handles `ServerModel` events. No guarantee that an event accompanies every change. |
| <a name="e24"></a>E24 | [OpenAI, CLI `0.180.0-alpha.5.1`](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5.1) | Official documentation | Release reference for E02 and E21–E23. Cannot authenticate an installed binary. |
| <a name="e25"></a>E25 | [OpenAI, CLI `0.166.0`](https://github.com/openai/codex/releases/tag/rust-v0.166.0) | Official documentation | Release reference for E07. Cannot establish a user's configuration. |
| <a name="e26"></a>E26 | [ModelTrace, method and limitations](https://github.com/xqy2006/ModelTrace/blob/9dfc8ae9e6a162b5a7f27e088bf7db7e2ecca6ab/README.md) | Third-party methodology | `9dfc8ae` · Challenges, scoring and rejection rules. Exact builds and reference banks used in the reports remain unverified. |
| <a name="e27"></a>E27 | [Issue #70077](https://github.com/openai/codex/issues/70077) | User report | Dec 22 · Quotes and links to E15. Used for attribution only. |

### Context and attribution

- The [Dubias project page](https://github.com/Ikaleio/dubias) identifies the tool. E08 links to the specific documentation reviewed.
- Forum timestamps come from [post 11 in the November thread](https://community.openai.com/t/1414487/11.json) and [post 2 in the December thread](https://community.openai.com/t/1444569/2.json). We used the `created_at` values for the support replies.
- [OpenAI's event page](https://forum.openai.com/public/events/codex-is-for-everyone-why-codex-matters-beyond-code-fa40puy7wi) identifies Sottiaux's role. The [public copy of his reply](https://www.nitter.cf/thsottiaux/status/2134922280706945312) and the quotation in [E27](#e27) refer to the same X post.
- [Banthropic on X, Dec 21 at 14:03 UTC +0](https://x.com/Banthropic/status/2135013174550335878) · [Public copy](https://teapawt.net/Banthropic/status/2135013174550335878). Our satire is listed for editorial context only.

### Verification note

**Official confirmation.** OpenAI documents the existence and eligibility rules of Luna Reserve in [E12](#e12). That confirmation does not extend to its use on any disputed request.

**Documented observation.** We traced how the client populates the log field in [E21](#e21) and [E22](#e22). We also recounted the rankings in [E09](#e09). Those checks establish what the code says and whether the published numbers add up. They cannot authenticate the underlying sessions.

**Unverified allegation.** Claims that OpenAI deliberately served a cheaper model while deducting usage at a more expensive rate lack request-level serving and accounting records.

We did not reproduce the fingerprinting tests, verify account states or inspect OpenAI's internal routing or billing records. Several reports share tools or cite one another. Their number cannot establish prevalence. GitHub hosts these reports in OpenAI's repository, but the reports come from users.

We checked public copies of the X posts and the quotation in E27. We could not read the X originals directly. Times for X posts come from their post IDs.

---

## 13. Updates and corrections

### December 28, 2026 — Initial review

We reviewed the December reports, traced the log field and server-model warning in the client, and recounted the configuration matrix. The [November support response](#e14) and [December analytics report](#e18) are dated in UTC +0. The original reporting window for the analytics data is preserved in section 7.

### December 29, 2026 — Scope of the test and support replies

Our original summary singled out the 14 GPT-6.3 Astra configurations. We now show how often both tools ranked GPT-5.6 Luna first across all nine model choices in [E09](#e09). The counts in the original table stand. The results still leave the serving models and usage deductions unverified.

We also clarified which conclusions came from OpenAI Support in [E14](#e14) and [E16](#e16), distinguished the posting time from the reporting window in [E18](#e18) and relabeled the Sol test in [E05](#e05) as a comparison. We could not independently verify which model produced the answers in that comparison.

### Related coverage by Banthropic

On December 21, Banthropic published [*Turing Test Pro*](https://x.com/Banthropic/status/2135013174550335878), a joke about how a customer could tell whether the model they paid for was the one that answered. It named no provider and carries no evidentiary weight here.

### What would change this assessment?

We will update this record as more evidence becomes available. The following developments would be particularly useful.

- A technical explanation from OpenAI.
- Independently reproduced experiments with appropriate controls.
- Verified records connecting requested models, serving models and usage deductions.
- Corrections to the published fingerprinting results.
- Documented changes to routing disclosures or usage reporting.
- Confirmed refunds, restored usage or other remedies.

Evidence demonstrating that the suspected substitution did not occur would be equally relevant to this record.

---

*Last reviewed December 29, 2026.*

*This case remains open for further evidence, company responses and corrections.*

[Receipts by Banthropic](../../README.md) · [Banthropic on X](https://x.com/Banthropic)
