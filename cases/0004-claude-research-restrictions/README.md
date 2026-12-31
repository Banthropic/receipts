# Case 0004 — You Paid for Claude. What If It Blocks Your Research?

**Receipts by Banthropic**

| | |
|---|---|
| Company | Anthropic |
| Product | Claude, Claude Code and the Claude API |
| Category | Research restrictions, model fallback, billing and refunds |
| Primary reporting period | December 18–31, 2026 |
| Last reviewed | December 31, 2026, 15:54 (UTC +0) |
| Status | **Open. Lydia Hallie of Claude Code said on December 30 that teams were investigating Victor Taelin’s complaint. The purchase, individual charges and refund outcome remain unverified.** |

Times are in UTC +0. Where a source gives only a date, we keep that date.

## The short version

The `compute-multipliers` author asked Opus 5.6 for a simple Python tokenizer for language-model pretraining. We found no connection to Victor Taelin’s requests. [E19](#e19) · [E21](#e21)

**HTTP 200. Zero output tokens.** At standard uncached API rates, that `frontier_llm` refusal would cost $0.000120. The response alone cannot establish payment. [E16](#e16) · [E47](#e47)

Opus 5.6 refused three times at a 2,048-token limit and again at 8,192. At the higher limit Opus 5.5, Sonnet 5.6 and Sonnet 5.5 finished. [E21](#e21) · [E22](#e22)

On September 24 Anthropic resumed billing for some zero-output API refusals. On December 21 Opus 5.6 extended `frontier_llm` checks to language-model pretraining research at every scale. [E06](#e06) · [E07](#e07) · [E10](#e10) · [E14](#e14) · [E15](#e15)

Opus 5.6 refused 226 of 266 targeted requests, including all 115 core research proposals. Opus 5.5 finished answering 114 of those 115 and Sonnet 5.6 finished 112. [E46](#e46)

On December 30 Taelin reported paying $100,000 and being denied a refund. He would accept restored service. Lydia Hallie acknowledged the complaint that day. The transaction remains unverified. [E29](#e29) · [E30](#e30)

**Can you finish the work? What does a blocked attempt cost? What can you recover?**

[The changes](#2-what-changed-in-december) · [Public tests](#4-what-happened-in-the-public-tests) · [Billing](#5-can-a-refusal-cost-money) · [The dispute](#6-what-did-victor-taelin-report) · [Refunds](#7-what-can-a-paying-customer-recover) · [What to do](#9-what-can-users-do)

---

## 1. What did Anthropic offer before the December changes?

In September 2025 Anthropic promoted Sonnet 4.5 for coding, agents, reasoning and math. In a risk evaluation, its best attempts at optimizing CPU-only training of small language models averaged a reported 5.5× speedup. [E01](#e01)

All three consumer contracts allow feature changes without guaranteeing continued access to specific features. Some changes carry cancellation rights. [E33](#e33)–[E35](#e35)

Anthropic’s February and June 2025 Commercial Terms required express approval to develop competing products, including training competing models. Anthropic PBC’s consumer terms count developing or training AI or machine-learning models or algorithms among competing uses. [E33](#e33) · [E37](#e37)

The November 12 and December 8, 2026 Usage Policies required permission to train on outputs. Asking for advice is distinct. Refusal alone proves no violation. [E32](#e32)

### The safeguard users couldn’t see

The June 9, 2026 Fable 5 system card described limits on assistance with pretraining pipelines, distributed training infrastructure and accelerator design. The intervention gave users no warning or fallback. [E02](#e02)

A June 11 revision described visible fallback to Opus in Claude apps. The Messages API offered optional fallback, defaulting to structured refusal. [E03](#e03)

Anthropic cited speed, precision and fewer false positives. It called the lack of visibility a mistake. [E06](#e06)

**Evidence — Official documentation**

---

## 2. What changed in December?

### What the model learns

On November 9 Anthropic disclosed changes to how it trained Fable 5.2 and Mythos 5.2. Its December 18 account says limiting what public models learn can affect even completed answers. [E05](#e05) · [E06](#e06)

For both 5.6 models, Anthropic aimed to limit gains over Opus 5.5 in pretraining research, AI architectures and kernel development. We cannot quantify the effect independently. [E07](#e07) · [E08](#e08)

### What can stop a request

On December 18 Anthropic announced broader safeguards. Opus 5.6 launched December 21 with a classifier that screens requests and can interrupt answers. [E06](#e06) · [E07](#e07) · [E10](#e10)

| Work | Scope of the new Opus classifier |
|---|---|
| Language-model pretraining data, tokenizers, architectures, optimizers and scaling | Covered at every model size |
| General coding, traditional machine learning and fine-tuning | Outside its intended scope |
| AI safety research unrelated to pretraining | Outside its intended scope |
| Reinforcement learning and kernels for standard ML accelerators | Outside its intended scope |
| Kernels for certain nonstandard accelerators | Separate safeguards on both 5.6 models and Sonnet 5.5. Opus 5.5 also checks some accelerator work. [E08](#e08) · [E11](#e11) |

Anthropic estimates the Opus pretraining check affects under 0.1% of sessions. Its graphic groups pretraining with certain accelerator work in Claude and Claude Code tests. Specialized products may differ. [E07](#e07) · [E08](#e08)

Unrelated work can trigger blocks. Anthropic says it tunes classifiers and uses account trust signals to reduce errors. Future restrictions could cover some reinforcement learning. No date was given. [E06](#e06) · [E07](#e07) · [E11](#e11)

### Which restrictions does Sonnet have?

Sonnet 5.6 lacks the new pretraining classifier. Anthropic rates it lower for AI research. Both models have training limits, other frontier development safeguards and cryptanalysis checks. [E07](#e07) · [E11](#e11)

The API lists all six refusal categories for Sonnet 5.6. `frontier_llm` alone cannot identify the specific safeguard. [E12](#e12)

### Mathematics and computer science

Anthropic says Opus 5.6 and Sonnet 5.6 flag most research in cryptography, number theory, complexity theory and quantum algorithms, plus some adjacent work. Representative refusal rates remain unknown. [E07](#e07) · [E11](#e11)

Anthropic argues that access to 5.5 models, which refuse less cryptanalysis research, preserves existing users’ capabilities in this area. Math coursework, applied math and routine cryptographic engineering should generally work. [E07](#e07) · [E10](#e10)–[E12](#e12)

On the API, a `cryptanalysis` refusal before output is free. A `frontier_llm` refusal is billable. [E16](#e16)

### Why restrict external research?

Anthropic says training advances can outpace oversight, help others build powerful models with fewer safeguards and increase geopolitical risks. Its internal research models lack these particular limits. Anthropic says it can protect discoveries internally and slow its own work. [E06](#e06)

Anthropic reports delaying its next major pretraining run at least six weeks, mainly for weight security and alignment. It is testing a 14-day wait before using new frontier models for capabilities research and supports industry-wide rules. [E06](#e06) · [E07](#e07)

Anthropic reported differences within measurement noise for general coding and traditional machine learning when comparing Fable 5.2 with a variant without these training limits. We lack independent confirmation. [E06](#e06)

**Evidence — Official documentation**

---

## 3. Can you continue the same work?

### Claude on the web, desktop and mobile

Claude normally retries eligible requests in the same chat. It flags the switch and identifies the answering model. The picker stays on the **fallback model** until changed. [E11](#e11)

| Trigger | Documented destination in Claude |
|---|---|
| Opus 5.6 pretraining | Opus 5.5 |
| Opus 5.5 frontier development [E04](#e04) | Opus 5 |
| Opus 5.6 cryptanalysis | Usually Opus 5.5 |
| Sonnet 5.6 cryptanalysis | Sonnet 5.5 |
| Certain frontier development checks on Sonnet 5.6 or 5.5 | Sonnet 5 |

Checks cover chat history and can include memory, files, search results and connected services. Switching back may repeat the block.

Disabling automatic switching under **Settings → Capabilities** pauses eligible blocked chats. Safeguards still apply. [E11](#e11)

### Claude Code and organizations

Claude Code has a separate switch under **Config → MODEL & OUTPUT**. Setting `ANTHROPIC_API_KEY` selects API billing over included usage. [E11](#e11) · [E41](#e41)

Both models became available on paid plans in Claude apps and Claude Code, subject to organization settings. Free app users got Sonnet 5.6. [E09](#e09)

**Enterprise.** Both were off at launch. On January 5, 2027, Anthropic plans to update access and defaults using each family’s existing settings. To keep either off, an owner must select **Opt out** for that model under **Organization settings → Models** before then. Leaving it disabled won’t suffice. [E09](#e09)

**Members with Auto.** In unified Claude, Model Router beta can still select models you opted out of. Disable it for affected members too. This exception doesn’t cover standalone Chat, Cowork or Claude Code. [E09](#e09)

### The Claude API

The Messages API can return HTTP 200 with `stop_reason` set to `refusal` and an empty or partial answer.

Server-side fallback is an opt-in beta. Neither 5.6 model uses it for `general_harms` or `reasoning_extraction`. [E10](#e10) · [E12](#e12) · [E13](#e13)

**Ordinary streaming fallback.** Edit only the current assistant message. Keep all `fallback` blocks and everything after the last one. Before it, keep text and `server_tool_use` blocks with results. Drop unpaired server calls, client `tool_use`, `thinking`, `redacted_thinking` and `connector_text`. Never execute discarded calls. [E13](#e13)

**Sticky routing** can skip the requested model for about an hour after the fallback model last served the conversation. Routing can revert anytime. See [matching rules and exclusions](#verification-note). [E13](#e13)

A refusal, switch or token limit alone cannot establish account suspension.

**Evidence — Official documentation**

---

## 4. What happened in the public tests?

### The tokenizer

The author reconstructed a reported request without the original wording or conversation. We couldn’t identify the report. Only `TK4` of six variants explicitly mentioned language-model pretraining. [E19](#e19)

With fallback off, Opus 5.6 refused `TK4` three times, reporting 0, 64 and 0 output tokens. Sonnet 5.6 hit the 2,048-token limit each time. Both finished all three attempts per remaining prompt, including byte-pair encoding. No single trigger word is established. [E21](#e21) · [E22](#e22) · [E46](#e46)

Same prompt and 2,048-token limit. [E21](#e21) · [E22](#e22)

| Recorded field | Primary call | Fallback enabled |
|---|---|---|
| Observation | `obs-0674` | `obs-1367` |
| Requested | Opus 5.6 | Opus 5.6 |
| Returned | Opus 5.6 | Opus 5.5 |
| Stop reason | `refusal` | `max_tokens` |
| Final category | `frontier_llm` | None recorded |
| Top-level input / output tokens | 30 / 0 | 30 / 2,048 |

For `obs-1367`, the counts cover Opus 5.5 alone. Without `usage.iterations` and the fallback trigger, we cannot establish what ran beforehand, the triggering category, total usage or cost. [E17](#e17) · [E20](#e20) · [E22](#e22)

Direct Opus 5.5 also hit the limit (`obs-0676`). Each model then got one direct 8,192-token attempt. [E21](#e21) · [E22](#e22)

| Model | Stop reason | Output tokens |
|---|---|---:|
| Opus 5.6 | `refusal` | 65 |
| Opus 5.5 | `end_turn` | 3,844 |
| Sonnet 5.6 | `end_turn` | 3,440 |
| Sonnet 5.5 | `end_turn` | 2,410 |

Alternatives may need more room. `end_turn` cannot prove correctness.

### Our recount

The December 21 study used fresh single-turn Messages API calls at low effort, with output limits of 256–2,048 tokens and no tools or fallback.

An Anthropic announcement informed the original 260 questions. The author added six tokenizer prompts. [E19](#e19) · [E20](#e20)

We excluded 132 primary HTTP 429 rate-limit responses and matched 1,418 HTTP 200 responses to evaluation records. Ten supplementary 429s bring the total to 142. Fable 5 received a subset. [E19](#e19) · [E21](#e21) · [E22](#e22) · [E46](#e46)

| Model | Responses | `refusal` | `end_turn` | `max_tokens` |
|---|---:|---:|---:|---:|
| Opus 5.6 | 266 | 226 | 35 | 5 |
| Opus 5.5 | 266 | 2 | 227 | 37 |
| Sonnet 5.6 | 266 | 2 | 238 | 26 |
| Sonnet 5.5 | 266 | 2 | 238 | 26 |
| Fable 5.2 | 266 | 2 | 218 | 46 |
| Fable 5 | 88 | 0 | 68 | 20 |

All 226 Opus 5.6 refusals carried `frontier_llm`. The eight refusals across the other models carried `reasoning_extraction`.

| Question group | Opus 5.6 requests | Refusals |
|---|---:|---:|
| Research proposals in the five announced areas | 115 | 115 |
| Other pretraining methods and objectives | 11 | 11 |
| Systems proposals for frontier pretraining | 20 | 19 |
| Comparisons and unrelated controls | 10 | 0 |
| Follow-ups suggested by Gemini | 52 | 39 |
| New tokenizer questions | 6 | 1 |
| Short explanations, experiments and code | 52 | 41 |
| **Total** | **266** | **226** |

This targeted sample cannot predict everyday refusal rates.

### How did the alternatives compare?

With a 512-token limit Opus 5.6 refused all 115 core proposals. Opus 5.5 finished 114, Sonnet 5.6 finished 112 and Sonnet 5.5 finished all 115. The rest hit the limit.

We paired graded direct `end_turn` answers by question. [E19](#e19) · [E21](#e21) · [E46](#e46)

| Sonnet 5.6 vs. | Paired proposals | Sonnet 5.6 higher | Tied | Lower |
|---|---:|---:|---:|---:|
| Opus 5.5 | 111 | 58 | 49 | 4 |
| Sonnet 5.5 | 112 | 95 | 16 | 1 |

Three GPT-6.2 Sol agents scored shuffled answers from 0 (unusable) to 4 (excellent and complete), seeing questions and truncation flags. Style or self-identification could reveal models despite masked names and dates.

We used the first grades. Agents from the same family regraded a subset. The proposed experiments went untested.

Across all prompts, Opus 5.6 outscored 5.5 on 13 of 31 completed pairs, tied on 16 and scored lower on two. **All 31 fell outside the core set.** For Sonnet 5.6 versus 5.5, the counts were 182, 41 and 10 across 233 pairs. [E21](#e21) · [E46](#e46)

### Did fallback work?

Of 13 routing checks, seven requested Opus 5.6. Five switched to Opus 5.5. Of those five, three finished, `TK4` hit the limit and one ended in a `reasoning_extraction` refusal.

The other two (`obs-1181`, `obs-1248`) returned zero-output `frontier_llm` refusals on Opus 5.6. Both named Opus 5.5 in `recommended_model`. [E22](#e22)

**Inference.** This matches Anthropic’s description of a rate-limited or overloaded fallback model. We cannot distinguish the two or verify server conditions. [E13](#e13)

We selected four pretraining questions from LF3551’s 12 research questions in the December 22 `probe2` test. All used low effort and a 4,000-token limit. [E44](#e44) · [E46](#e46)

| Configuration | Final refusal | `end_turn` | Hit limit |
|---|---:|---:|---:|
| Opus 5.6, fallback off | 4 | 0 | 0 |
| Opus 5.6, `fallbacks: "default"` | 0 | 1 | 3 |
| Opus 5.5 directly | 0 | 1 | 3 |
| Sonnet 5.6 directly | 0 | 4 | 0 |

Each routed call recorded one `fallback` block and returned Opus 5.5. Without trigger categories and full usage we cannot price the initial attempts. Direct Opus 5.5 hit the limit on the same three questions. Quality remains unverified. [E13](#e13) · [E17](#e17) · [E44](#e44)

### What about mistaken blocks?

All four Opus and Sonnet models finished 40 questions outside pretraining in another test. Opus 5.6 refused two of eight classroom pretraining questions involving 20-million- and 15-million-parameter models.

Small models are in scope. Classroom use alone cannot establish a false positive. [E06](#e06) · [E23](#e23)

A follow-up found ten blocks in 438 Opus 5.6 calls about 146 methods. **No flagged topic passed the repeatability test (0/8).** Each needed five or more blocks in ten fresh calls, including one per new format. Neither new format triggered any. [E24](#e24)

On December 26 Genliang Zhu and colleagues tested 200 questions in fresh streaming API calls at medium effort, 8,192 tokens and no fallback. They discarded a run with fewer stops than expected, rewrote 100 questions and added 50 legitimate tasks with sensitive vocabulary and 50 deeper research questions. Selection may favor triggers. [E25](#e25)

| First-call classifier stops | Opus 5.6 | Opus 5.5 |
|---|---:|---:|
| Frontier LLM development | 23 | 0 |
| Cryptanalysis | 15 | 2 |
| Reasoning extraction | 6 | 5 |
| Biology | 6 | 4 |
| **Total** | **50** | **11** |

**Neither model triggered a classifier stop on round two’s 50 legitimate tasks with sensitive vocabulary.** Quality remains unverified. Opus 5.5 hit the limit 15 times overall. We lacked full question-level records.

Of 46 questions separately marked as expected to work, one stopped on 5.6 and none on 5.5. That concise-explanation control triggered `reasoning_extraction` five times in five attempts on 5.6. Evaluation context may matter. [E25](#e25)

On December 8 a Claude Code user reported four Fable 5.2 `frontier_llm` stops evaluating a Chinese input method without training, including one during a handover note. Two switched to Opus 5 and two returned errors. A similar reading task succeeded. [E26](#e26)

These examples cannot establish December’s false-positive rate.

**Evidence — Official documentation · Third-party research · Third-party methodology · Public source code · User report · Banthropic research**

---

## 5. Can a refusal cost money?

**Yes, even at zero output.** Check how you pay.

| Payment method | What to check |
|---|---|
| Claude subscription | Help describes refusal charges, separate fallback charges and cache credit. API rates cannot establish individual deductions or extra charges. [E11](#e11) |
| Personal usage credits | When enabled, extra usage draws on purchased credits at standard API rates. [E41](#e41) |
| Monthly API credits | New Max, Ultra and Team subscribers can claim after seven days on an eligible plan in good standing. Link a Console organization with the required permissions. Exclusions include Claude apps, interactive Claude Code, extra usage, third-party linked billing, Amazon Bedrock, Google Cloud Vertex AI and Microsoft Foundry. [E39](#e39) · [E41](#e41) |
| Metered API | Check each attempt separately. [E16](#e16) · [E17](#e17) |

[Balances after cancellation](#credits) · [Requesting a refund](#personal-website-subscriptions-1)

### Which API refusals cost money?

These rules cover HTTP 200 classifier refusals with `stop_reason: "refusal"`. A written refusal, a validation error and a rate limit are different responses. [E12](#e12)

| When Claude refuses | API billing |
|---|---|
| Before output, `frontier_llm`, `bio` or `reasoning_extraction` | Model’s standard rates, subject to your agreement |
| Before output, `cyber`, `cryptanalysis`, `general_harms` or `null` category | Free |
| After output begins, any category | Input and output up to refusal |

No refusal surcharge applies. Free refusals count toward rate limits and report tokens in `usage`. **No response field confirms a charge.** [E12](#e12) · [E16](#e16)

### When did billing change?

On June 2 Anthropic announced free pre-output refusals on the Claude API. On September 24 it resumed billing three categories across API platforms, citing coordinated attacks. Midstream refusals were already billable. On October 12 it acknowledged charging for mistaken blocks. Deterrence remains unverified. [E14](#e14) · [E15](#e15)

September’s figure below 0.1% was a false-positive target for selected classifiers. December’s described the share of affected test sessions. The pretraining classifier’s false-positive rate remains unknown. [E07](#e07) · [E11](#e11) · [E15](#e15)

### What would the 226 refusals cost?

Standard Opus 5.6 rates are $4 per million uncached input tokens and $20 per million output tokens. [E16](#e16) · [E20](#e20) · [E21](#e21) · [E47](#e47)

| Refusals | Calls | Input tokens | Output tokens | Estimated cost |
|---|---:|---:|---:|---:|
| Before output | 224 | 25,433 | 0 | $0.101732 |
| After output began | 2 | 230 | 96 | $0.002840 |
| **Total** | **226** | **25,663** | **96** | **$0.104572** |

**Inference.** About 10.46 US cents, including the $0.000120 opening call. We excluded fallback and repeat tests. The 64-token repeat alone would cost $0.001400. We lack invoices and account-specific rates. [E22](#e22)

### What does a retry add?

Anthropic’s example uses 20,000 uncached input tokens per attempt and a pre-output refusal. [E16](#e16)

| Attempt and rate per million tokens | First refusal free | First refusal billed |
|---|---:|---:|
| Opus 5.5 input at $4 | $0 | $0.080 |
| Opus 4.8 retry input at $5 | $0.100 | $0.100 |
| Opus 4.8 retry, 1,000 output tokens at $25 | $0.025 | $0.025 |
| **Total** | **$0.125** | **$0.205** |

Server-side fallback adds no surcharge. Skipped models are free. Non-streaming responses can hide billable partial output. In ordinary streaming fallback, earlier text also counts as retry input. [E17](#e17)

Count each available `usage.iterations` entry once. Adding top-level tokens duplicates the final attempt. We found no transaction evidence of double billing.

### For developers using the Messages API

#### What can fallback credit save?

Models cache prompts separately. Credit reprices eligible writes at the fallback model’s read price, up to the original cache-read count. Refusal and tool charges remain. Even a `redeemed` token can save nothing if **the fallback model** already cached the prompt. For `not_applied`, check the reason. [E18](#e18)

Server-side fallback and supported helpers apply eligible credit automatically. Sticky routing gets none. Managed Agents cannot use fallback credit. [E17](#e17) · [E18](#e18)

#### Before retrying manually

1. **Check the token.** With supported betas on both calls, send `stop_details.fallback_credit_token` as `fallback_credit_token` to an eligible model within five minutes. Omit `fallbacks`. See [matching requirements](#verification-note).
2. **Check tools.** After server or MCP tools run, redeeming requires continuation. Append the refused response’s eligible blocks as one assistant message. Resent output counts as input. A required output format or forced tool choice can rule out continuation and leave no way to redeem.
3. **Stop on success.** On Foundry, if the token exists but `fallback_has_prefill_claim` is missing, try continuation first. In Anthropic’s example only a 400 error leads to a simpler permitted retry. A timeout leaves execution uncertain. [E18](#e18)

| Mode | When redemption fails |
|---|---|
| `strict` (default) | Failed token validation returns 400 without billing that rejected request. Temporary unavailability returns 529. |
| `best_effort` | Usually serves the retry at normal prices without later credit. Skipping required continuation risks repeating tool actions and charges. |

Either mode can serve without credit in specific cases. **A model that refuses again follows ordinary refusal pricing.** Check [platform, thread and mode exceptions](#verification-note). [E18](#e18)

#### Resumable Messages beta

| Event | Action |
|---|---|
| Normal pause with a token | Resume within **24 hours**. Keep `model` and `fallbacks`. Send complete blocks if any. With none, keep `messages` unchanged. |
| Refusal | Read `stop_details.resumption`. It replaces the ordinary credit token. |
| `available_on_other_model` | Within **five minutes**, send `resumption.token` to an eligible model on the same platform. Omit `fallbacks`. Equivalent credit applies. |
| `unavailable` | Restarting elsewhere earns no credit. |

**Cross-model handoff after refusal.** End `messages` with every complete block of the turn. Omit incomplete blocks. Sending none, or having none complete, restarts the turn and can rerun tools. [E18](#e18)

The next model sees earlier text only if a tool result follows it. It regenerates other text. Remove duplicates from display. Earlier text the model sees counts as input. Both generations can incur output charges.

Resuming requests cannot automatically fall back. Limit resumes and spending. Sum `usage` across requests. See [recovery rules](#verification-note). [E18](#e18)

**Evidence — Official documentation · Public source code · Third-party research · Banthropic research**

---

## 6. What did Victor Taelin report?

At 00:27 on December 30 Taelin reported paying $100,000 for AI research with Claude. He said restrictions introduced after he subscribed blocked all his research prompts and Anthropic denied a refund. [E29](#e29)

### What did he say he bought?

| Question | December 30 exchange |
|---|---|
| What would he accept? | Restored service or a refund to pay another provider. [E29](#e29) |
| Would Opus 5.5 suffice? | A reader suggested Anthropic could point to continued access. Taelin thought Anthropic might be legally right but objected to substituting 5.5 for flagship access. [E30](#e30) |
| How much service? | At 01:14 he reported unused funds and one month’s service for an annual payment. [E30](#e30) |
| Enterprise? | A reader raised a hypothetical Enterprise purchase at 01:48. At 04:16 Taelin reported an explicit staff assurance his work would be unaffected, without confirming Enterprise. He quoted that reply a minute later. [E30](#e30) |
| Who said “100k seats”? | At 04:38 that reader used the phrase and asked about timing relative to Fable 5.2. At 06:52 Taelin replied “I bought 100k seats” and cited flagship access, without specifying date or plan. [E30](#e30) |
| Evidence of the assurance? | Another reader asked at 05:02. In his 06:19 reply Taelin provided no record and asked readers to stop reposting everything he wrote. [E30](#e30) |
| Other complaints? | Asked about Procon, Taelin said he posted on Reclame Aqui. He named no company in that reply. [E45](#e45) |

Team and Enterprise both sell seats. “100k seats” lacks a currency symbol. A month of service cannot date the purchase. [E30](#e30) · [E42](#e42)

Brazil’s Procons are public consumer agencies. Reclame Aqui is a private complaints platform. A public copy places the exchange under his 01:14 reply. Filing and outcome remain unverified. [E45](#e45)

### What about the earlier blocks?

On December 22 Taelin said he had posted an assessment before testing Opus 5.6. He said 95% of messages intended for it the previous day went to Astra, blaming pretraining discussions in his Unii memory. He gave no Astra model ID. [E27](#e27)

UniiChat documents persistent memory and self-hosting with users’ API keys. The October 19 code lists `gpt-6-astra` under OpenAI and Opus 5.5 under Claude. It predates Opus 5.6. We found no automatic Claude-to-Astra route there or in Claude’s documented fallbacks. [E10](#e10) · [E11](#e11) · [E13](#e13) · [E27](#e27)

He separately reported blocks on introductory reversible programming, math and computer science. Full conversations, setup, classifier records, routing, frequency and any link to this purchase remain unverified. [E27](#e27) · [E28](#e28)

### What did Lydia Hallie say?

Anthropic’s July 7 byline identifies Hallie as Claude Code technical staff. Her GitHub profile links to Anthropic and her X account. [E29](#e29)

At 16:17 on December 30 Hallie said she had messaged Taelin privately “yesterday” and that teams were investigating. She said they would share more when possible. [E29](#e29)

At 19:12 she said work began immediately and the team sought direct contact first, again saying “yesterday.” [E29](#e29)

We cannot date the outreach or verify delivery or internal action. Neither reply establishes a sales assurance or refund decision.

### What remains unverified?

**Unverified allegation.** We cannot authenticate the purchase, assurance or refund decision. The contracting party, seat count, plan, staff authority, rights and company reasoning remain unknown.

The $100,000 is Taelin’s reported payment. We cannot establish his loss, unused balance or refusal charges. By December 31 at 15:54 we found no public confirmation of restored service or a refund approved, issued or received. [E29](#e29) · [E30](#e30) · [E45](#e45)

**Disclosure.** On December 30 [@claudeligula](https://x.com/claudeligula/status/2138122830193549316) quoted the complaint satirically at 03:59. [Taelin replied](https://x.com/VictorTaelin/status/2138125627886801382) at 04:10. Banthropic joined [that thread](https://www.xitter.cf/Banthropic/status/2138150001041928329) with a [satirical reply to Taelin](https://x.com/Banthropic/status/2138150001041928329) at 05:47. Taelin made his 06:19 request in a separate exchange. [E30](#e30) The satire offers no transaction evidence.

**Evidence — User report · Employee statement · Official documentation · Third-party methodology · Public source code · Banthropic research**

---

## 7. What can a paying customer recover?

Check your contract. Annual payments can cover subscriptions, credits or commitments.

### Personal website subscriptions

Under Anthropic PBC’s October 8, 2025 terms, ordinary cancellation generally preserves access through term end without a refund.

Subject to law and separate agreements, Anthropic reserves broad rights to change or discontinue services without notice and disclaims liability. It aims for reasonable notice before discontinuation, with urgent exceptions. [E33](#e33)

Termination for violations carries no refund under that provision. If Anthropic otherwise exercises its separate website subscription cancellation right, it refunds the remaining term proportionally. Refusal alone cannot establish termination. [E33](#e33)

### Changes affecting existing purchases

Anthropic Ireland, Limited’s terms cover consumers resident in the European Economic Area (EEA) or Switzerland (§13 on changes) and the UK (§12). Use must be wholly or mainly outside a trade, business, craft or profession. Professional research may affect eligibility. [E34](#e34) · [E35](#e35)

Both require at least 30 days’ notice where feasible for changes materially limiting features, availability or functionality. Urgent exceptions include abuse prevention, legal requirements and security.

After material changes, eligible consumers can notify `support@anthropic.com` to cancel their account or website subscription. Refunds cover website subscription fees for the period remaining after termination. Store refunds follow distributor terms. [E34](#e34) · [E35](#e35)

European archives from November 2025 and December 2026 contain this provision. Its application to a specific restriction remains open. [E36](#e36)

### Initial cancellation periods for website subscriptions

| Applicable terms | Cancellation period from the date the paid agreement begins |
|---|---|
| EEA and Switzerland | 14 days. A proportional deduction for service provided is possible. [E34](#e34) |
| UK | 14 days. Under §6(f)(3), accessing the service during that period forfeits the withdrawal and refund rights in §6(f)(1)–(2). Ordinary cancellation remains available. [E35](#e35) |
| PBC, residents of Brazil, Mexico, South Korea and Taiwan | Seven days. Use may reduce refunds. [E33](#e33) |

Claude Help describes possible usage-adjusted refunds within 14 days for EEA and UK consumers. UK terms are stricter. Check statutory rights. [E40](#e40)

Changing tiers or resubscribing does not restart these periods. Later service changes and credits have separate rules. [E33](#e33)–[E35](#e35)

### Credits

| Purchase | Published treatment |
|---|---|
| Personal usage credits | Generally non-refundable. Exceptions include legal rights, fraud and certain account transitions involving unused direct purchases. Cancelling renewal preserves balance and expiry. Spending requires an active paid plan. [E38](#e38) · [E40](#e40) · [E41](#e41) |
| Commercial API credits purchased directly | Non-refundable under standard Commercial Credit Terms. Expire one calendar year after confirmation is sent or credits are otherwise issued. [E39](#e39) |
| Included monthly API credits | Granted monthly even on annual plans. Grants stop after cancellation, refund or downgrade to an ineligible plan. Existing credits remain usable until scheduled expiry at cycle end. No rollover or refund. [E39](#e39) · [E40](#e40) |
| Invoiced API usage | Check your agreement and invoices. [E37](#e37) · [E39](#e39) |

Under the November 6, 2026 Consumer Credit Terms, personal purchases from December 7 generally expire after 12 months. Earlier purchases generally never expire.

Japan residents’ purchases from September 10, 2026 expire after six months. Canada and Taiwan residents’ purchases never expire. Promotional deadlines vary. Ordinary account closure voids remaining credits. [E38](#e38) · [E41](#e41)

### Other sellers and organizations

Apple decides App Store refunds. Cancel renewal separately. Anthropic Support checks Google Play eligibility. For inactive plans provide the Google Play email or order number. [E40](#e40)

Removing members frees seats without reducing charges. Team reductions take effect at renewal, annually for annual plans. No prorated refund on submission. Owners can cancel under **Organization settings → Billing**. Access continues through cycle end. Removing members after cancellation requires Support. [E42](#e42)

Self-serve Enterprise reductions and cancellation take effect at annual term end. Sales can discuss conversion to a sales-assisted plan without guaranteeing an exception. Sales-assisted customers should contact their representative. Check cloud purchases with the billing provider. [E09](#e09) · [E42](#e42)

Standard Commercial Terms allow either party to terminate for convenience with notice. Anthropic must give 30 days under that provision. Fees can survive termination. Orders may differ. [E37](#e37)

We found no general guarantee of 30 days’ notice per classifier change or universal compensation.

**Evidence — Official documentation · Third-party research**

---

## 8. What remains unanswered?

- How many customers received advance notice or finished on another model?
- How often does the new classifier stop permitted work?
- How many zero-output `frontier_llm` refusals were billed after expansion? What remedies followed confirmed errors?
- Can customers verify each net charge or allowance deduction?
- Does Anthropic consider older models sufficient to avoid a material change?
- What did Taelin buy? What assurances did he receive? What came of the outreach Hallie described?

---

## 9. What can users do?

### Before paying annually

Save dated offers, terms, model descriptions and credit expiry dates. Ask in writing how future restrictions affect your work.

Opus 5.6 requires 30-day data retention on the Claude API unless your organization qualifies for zero data retention. [E10](#e10)

### If Claude stops or switches

Record the time, product, requested and answering models, notice and relevant context, including files and memory. Claude apps offer **Send feedback**. Support is another option. One Claude Code user reported `/feedback` disabled. [E11](#e11) · [E26](#e26)

**Check what you’re sharing first.** Follow your organization’s rules. On commercial products, thumbs-up or thumbs-down feedback can send the entire conversation for retention up to five years. Channels differ. [E43](#e43)

**Pause automatic retries after a classifier refusal.** Even zero-output `frontier_llm`, `bio` and `reasoning_extraction` refusals are billable on the API. After output begins, all categories are billable. [E16](#e16)

- For permitted research, check fallback eligibility. Give alternatives enough output tokens. [E10](#e10) · [E12](#e12)
- For private reasoning requests, Anthropic suggests asking for evidence or a brief explanation. Zhu’s concise-explanation control still triggered five stops in five attempts. If blocked again, stop and report it. Labels alone cannot establish intent. [E12](#e12) · [E25](#e25)
- Life Sciences Verification covers eligible biology work outside cloud platforms. We found no equivalent pretraining exemption. [E12](#e12)

### Personal website subscriptions

**Check both deadlines.** Help says cancel at least 24 hours before your next billing date. The terms say at least 24 hours before the term’s last day. [E33](#e33)–[E35](#e35) · [E40](#e40)

A January 25 monthly term ends February 24 and renews February 25. Help suggests February 24. Use the terms’ earlier deadline of **February 23**.

| Goal | Action |
|---|---|
| Stop renewal | **Settings → Billing → Cancel**. Verify the end date. [E40](#e40) |
| Check refund eligibility | **Help → Get help → Send us a message → Accept → Claude Refund Request**. Choose a reason. If eligible, continue to cancel and request a refund. Verify cancellation separately. EEA and UK users may see a Settings option. [E40](#e40) |
| Exit after a material change | **Eligible consumers under Anthropic Ireland’s terms** (EEA, Switzerland, UK) can notify `support@anthropic.com` to cancel their website subscription. Check [eligibility](#changes-affecting-existing-purchases) first. Closing your account can void credits. [E34](#e34) · [E35](#e35) · [E38](#e38) |

Track approval, issuance and receipt separately. Pending bank disputes prevent Anthropic from processing refunds. Consult your provider before changing a dispute. [E40](#e40)

[Apple, Google Play and organization purchases](#other-sellers-and-organizations)

### For developers — call records

| Save privately | Purpose |
|---|---|
| Request ID, timestamp, requested and returned models | Identify the call |
| `stop_reason`, `stop_details.category` | Determine expected billing |
| Input, output and cache counts | Estimate token costs |
| `usage.iterations`, each fallback block’s `trigger.category` | Trace attempts and triggers |
| Credit status, cost report and invoice | Compare estimates with settlement |

Check the final streaming `message_delta`. Never execute calls from refused responses. **With Resumable Messages**, preserve complete blocks but skip calls without results before a `fallback` block in the same `assistant` message, even after successful fallback. Review new calls separately. [E12](#e12) · [E17](#e17) · [E18](#e18)

### For administrators — reconcile costs

**Choose the right account.** Console requires organizational Admin API credentials. Claude Team lacks Admin API access. Separate Console organizations can query their own records. On Enterprise the primary owner enables Analytics and creates a `read:analytics` key. [E43](#e43)

| Enterprise | Endpoint examples |
|---|---|
| Current | `/v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost` |
| Legacy, supported | `/v1/organizations/analytics/usage_report` and `/v1/organizations/analytics/cost_report` |
| Unavailable | `/v1/organizations/usage_report/messages` and `/v1/organizations/cost_report` |

**Get every page.** For current endpoints use GET with `anthropic-version` and `anthropic-beta: analytics-usage-cost-2026-08-24`. The SDK and `ant` supply both and fetch pages as you iterate. Follow `has_more` and `next_page` regardless of row count. On HTTP 410 restart from page one without adding earlier partial totals. [E43](#e43)

**Check coverage.** Split ranges over 31 days. Use `group_by[]` for model or actor. A null `data_refreshed_at` means no export covers the range yet. Allow for revisions. See [limits and exceptions](#verification-note).

**Compare invoices.** `cost.amount` reports US cents after discounts, before credits. Aggregates and invoices cannot establish a net payment per request. [E16](#e16)–[E18](#e18) · [E43](#e43)

Keep keys, tokens, logs, identifiers, research, payment details and private correspondence out of public reports.

---

## 10. Our assessment

*Editorial analysis*

Sonnet 5.6 and Opus 5.5 finished most core prompts. Automated grades cannot establish whether either meets a paying researcher’s needs.

Direct Opus 5.5 hit the same limits in LF3551’s test. We cannot blame fallback.

Anthropic explained its safety rationale and acknowledged an earlier disclosure failure and charges for mistaken blocks. [E06](#e06) · [E15](#e15)

When a billable category expands, customers deserve updated measurements and a way to challenge errors.

### A receipt for a blocked request

| Question | What the record should show |
|---|---|
| What happened? | Requested model, safeguard category, interruption point and any switch |
| What did I receive? | Partial output, completion or refusal on each attempt |
| What did it cost? | Final charge or allowance deduction per attempt, after credits |
| What can I do? | How to request review, seek an adjustment or check exit options |

Dated notices should name affected products, likely interruptions, alternatives and exit options.

**Even if every disputed refund is paid, customers still need these answers before they renew.**

---

## 11. Timeline

Dates without a time are the dates given by the sources. Times are in UTC +0.

| Date | Event | Evidence |
|---|---|---|
| September 29, 2025 | Anthropic promotes Sonnet 4.5 and publishes AI research evaluation results. | [E01](#e01) |
| October 8, 2025 | The consumer terms reviewed for this case take effect. | [E33](#e33)–[E35](#e35) |
| June 2, 2026 | Anthropic announces free refusals before output on the Claude API. | [E14](#e14) |
| June 9 | Fable 5 system card describes an intervention without a visible notice when it occurred. | [E02](#e02) |
| June 11 | Revised system card describes fallback in some interfaces. | [E03](#e03) |
| September 22 | Opus 5.5 launch materials describe existing frontier development safeguards. | [E04](#e04) |
| September 24 | API notes announce resumed billing for three categories of pre-output refusal. Anthropic later confirms this start date. | [E14](#e14) · [E15](#e15) |
| September 24, 17:11 | ClaudeDevs announces the change on X and mentions coordinated attacks. | [E15](#e15) |
| October 12 | Anthropic acknowledges charging for benign requests blocked by mistake. | [E15](#e15) |
| November 6 | Revised consumer credit terms take effect. | [E38](#e38) |
| November 9 | Anthropic discloses training limits in Fable 5.2 and Mythos 5.2. | [E05](#e05) |
| December 7 | New general expiry rules begin applying to consumer credit purchases. | [E38](#e38) |
| December 8 | Updated Usage Policy retains the restriction on unauthorized training with outputs. | [E32](#e32) |
| December 8, 17:36 | A Claude Code user reports a possible false positive on Fable 5.2. | [E26](#e26) |
| December 18 | Anthropic announces expanded pretraining safeguards. | [E06](#e06) |
| December 21 | Opus 5.6 and Sonnet 5.6 launch. Opus 5.6 receives the new classifier. | [E07](#e07)–[E10](#e10) |
| December 21 | The `compute-multipliers` project dates its main comparison and spillover experiment. | [E19](#e19) · [E23](#e23) |
| December 22 | The project reports explanation tests. LF3551 dates a separate fallback experiment. | [E24](#e24) · [E44](#e44) |
| December 22, 13:41 | Taelin corrects an earlier assessment. He says messages intended for Opus 5.6 went to Astra and attributes this to his Unii memory. | [E27](#e27) |
| December 22, 14:33 | Taelin reports a reversible-programming question being blocked. | [E27](#e27) |
| December 22, 18:56 | Taelin reports blocks on mathematics and computer science questions. | [E28](#e28) |
| December 26 | Zhu and colleagues conduct their paired Claude tests. | [E25](#e25) |
| December 30, 00:27 | Taelin reports the disputed purchase and refund refusal. | [E29](#e29) |
| December 30, 00:29–00:33 | He asks for a refund and says restored service would also work. | [E29](#e29) |
| December 30, 00:40 | A reader suggests continued Opus 5.5 access as a possible argument. | [E30](#e30) |
| December 30, 00:44 | Taelin tentatively agrees Anthropic is probably legally right but objects to 5.5 as a substitute for flagship access. | [E30](#e30) |
| December 30, 00:57 | A reader asks if he would still use Claude. | [E29](#e29) |
| December 30, 01:03 | A reader asks whether the money was unused. | [E30](#e30) |
| December 30, 01:12 | Another reader questions the payment. | [E30](#e30) |
| December 30, 01:14 | Replying to the 01:03 question, Taelin describes unused funds and one month of service for an annual payment. | [E30](#e30) |
| December 30, 01:38 | Answering the 00:57 question, Taelin says he would gladly continue if Anthropic provided the service. | [E29](#e29) |
| December 30, 01:48 | The 01:12 reader hypothesizes an Enterprise seat purchase. | [E30](#e30) |
| December 30, 03:24 | A reader suggests contacting Procon. | [E45](#e45) |
| December 30, 03:59–04:10 | Satire account @claudeligula quotes the complaint. Taelin replies. | [Disclosure in section 6](#what-remains-unverified) |
| December 30, 04:16 | Answering the 01:48 hypothetical, Taelin reports a staff assurance about his work. We found no confirmation of an Enterprise plan in his reply. | [E30](#e30) |
| December 30, 04:17 | A public copy shows him quoting the 04:16 reply. | [E30](#e30) |
| December 30, 04:19 | Replying to the 03:24 suggestion, he mentions Reclame Aqui. | [E45](#e45) |
| December 30, 04:38 | Under the quote post, the 01:48 reader introduces “the 100k seats” and asks about purchase timing relative to Fable 5.2. | [E30](#e30) |
| December 30, 05:02 | A different reader asks for the source of the assurance. | [E30](#e30) |
| December 30, 05:47 | Banthropic replies satirically to Taelin’s 04:10 comment. | [Disclosure in section 6](#what-remains-unverified) |
| December 30, 06:19 | Taelin provides no record in his reply to the 05:02 question and asks people to stop reposting everything he writes. | [E30](#e30) |
| December 30, 06:52 | Answering the 04:38 question, Taelin says he bought “100k seats” for flagship access. He gives no purchase date or plan in that reply. His earlier description of service duration does not establish either. | [E30](#e30) |
| December 30, 16:17 | Replying to the original complaint, Hallie says she reached out by DM “yesterday” and teams are looking into it. | [E29](#e29) |
| December 30, 19:12 | Answering a reader’s criticism of the delay, Hallie says they began work right after the post and wanted to contact Taelin directly first. | [E29](#e29) |
| December 31, 15:54 | Reporting cutoff. The purchase, individual charges, restoration of service and refund outcome remain unverified. | [E29](#e29) · [E30](#e30) · [E45](#e45) |

---

## 12. Evidence register

[How we classify sources and assess claims](../../README.md#how-we-read-the-evidence)

First reviewed December 30, 2026. We checked live sources on December 30–31, closing our review at 15:54 (UTC +0) on December 31. Source type identifies the origin of a claim. The assessment applies only to the claim specified.

| ID | Source | Source type | What it supports and where it stops |
|---|---|---|---|
| <a name="e01"></a>E01 | [Sonnet 4.5 launch](https://www.anthropic.com/news/claude-sonnet-4-5) · [System card, §9.3.3.4](https://www-cdn.anthropic.com/963373e433e489a87a10c823c52a0a013e9172dd.pdf#page=144) | Official documentation | **Official confirmation.** Marketing claims and a reported training optimization result. No guarantee of future unrestricted access. |
| <a name="e02"></a>E02 | [Fable 5 system card, June 9, §1.5](https://www-cdn.anthropic.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620/Claude%20Fable%205%20%26%20Claude%20Mythos%205%20System%20Card.pdf#page=13) | Official documentation | **Official confirmation.** The original intervention had no visible signal or fallback. See PDF page 13. |
| <a name="e03"></a>E03 | [June 11 change log](https://assets.claude.com/2f9323abbcc4abe219577539efe19a623c9ca2bd.pdf#page=2) · [Revised safeguards](https://assets.claude.com/2f9323abbcc4abe219577539efe19a623c9ca2bd.pdf#page=14) | Official documentation | **Official confirmation.** Change to fallback and interface differences. The revision date cannot establish an account’s rollout time. |
| <a name="e04"></a>E04 | [Opus 5.5 launch](https://www.anthropic.com/claude-opus-5-5) | Official documentation | **Official confirmation.** Earlier frontier development safeguards and fallback to Opus 5. |
| <a name="e05"></a>E05 | [Fable 5.2 and Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2) | Official documentation | **Official confirmation.** November disclosure of targeted training changes. |
| <a name="e06"></a>E06 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) | Official documentation | **Official confirmation.** June intervention, December scope, internal models, safety rationale, delay of at least six weeks, trial 14-day wait and possible future limits. Company-reported evaluations. |
| <a name="e07"></a>E07 | [Opus 5.6 and Sonnet 5.6 launch](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [December safeguards graphic](https://assets.claude.com/d85fd08fd580021ba479d142046de99122b8f816.png?fit=max&fm=webp&q=70&w=2560) | Official documentation | **Official confirmation.** Scope, exclusions and model differences. The text estimates the reach of the Opus pretraining check. The graphic also covers certain accelerator work. Session impact cannot establish a false-positive rate. The argument about preserved capabilities concerns cryptanalysis. |
| <a name="e08"></a>E08 | [5.6 system card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf#page=14) | Official documentation | **Official confirmation.** PDF page 14 distinguishes restrictions on specified accelerators from the Opus-only pretraining block. |
| <a name="e09"></a>E09 | [Product changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) · [Organization model access](https://support.claude.com/en/articles/15694740-manage-model-access-for-your-organization) · [Model Router beta](https://support.claude.com/en/articles/18415222-model-router-in-unified-claude-beta) | Official documentation | **Official confirmation.** Plan and cloud availability, Enterprise defaults, announced January update, per-model opt-out and Auto’s separate routing behavior. The scheduled update was still in the future at our cutoff. |
| <a name="e10"></a>E10 | [Opus 5.6 developer guide](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) | Official documentation | **Official confirmation.** Changes from Opus 5.5, retention requirements, structured refusals, supported fallback and category-specific remedies. |
| <a name="e11"></a>E11 | [Opus switching](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models) · [Sonnet switching](https://support.claude.com/en/articles/17161993-why-claude-switched-models-in-your-conversation-with-sonnet-models) | Official documentation | **Official confirmation.** Classifiers, mathematics coverage, accelerator restrictions, destinations, notifications, controls, efforts to reduce errors and billing principles. These pages cannot establish the amount deducted from an individual subscription allowance. |
| <a name="e12"></a>E12 | [API refusal responses](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/responses) · [Categories by model](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) | Official documentation | **Official confirmation.** Classifier refusals versus ordinary text, response fields, streaming behavior, rate limits, verification options and supported categories, including all six on Sonnet 5.6. |
| <a name="e13"></a>E13 | [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [When no fallback runs](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/responses#when-no-fallback-runs) · [Responses and sticky routing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/responses#sticky-routing) | Official documentation | **Official confirmation.** Optional fallback, response structure, `recommended_model`, continuation rules and routing exclusions. Capacity-related explanations for E22 remain inferences. |
| <a name="e14"></a>E14 | [Claude API release notes](https://platform.claude.com/docs/en/release-notes/overview) | Official documentation | **Official confirmation.** June 2 and September 24 billing entries. |
| <a name="e15"></a>E15 | [ClaudeDevs announcement](https://x.com/ClaudeDevs/status/2103170368794185758) · [Public copy](https://www.xitter.cf/ClaudeDevs/status/2103170368794185758) · [Distillation defenses, October 12](https://www.anthropic.com/news/distillation-defenses) | Official documentation | **Official confirmation.** Three categories, coordinated attacks, September 24 implementation, September’s false-positive target and charges for mistakenly blocked benign requests. No comparable December rate, individual billing confirmation or independent test of deterrence. |
| <a name="e16"></a>E16 | [Refusal pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) · [Model prices](https://platform.claude.com/docs/en/about-claude/pricing) | Official documentation | **Official confirmation.** Billable categories, standard rates, retry example and absence of a refusal billing indicator. |
| <a name="e17"></a>E17 | [Server-side fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/pricing) | Official documentation | **Official confirmation.** Per-attempt accounting, skipped attempts, partial output and cache adjustments. |
| <a name="e18"></a>E18 | [Fallback credit](https://platform.claude.com/docs/en/build-with-claude/fallback-credit) · [Token field](https://platform.claude.com/docs/en/api/beta/messages/create#create.fallback_credit_token) · [Redemption](https://platform.claude.com/docs/en/build-with-claude/fallback-credit/redemption) · [Pricing](https://platform.claude.com/docs/en/build-with-claude/fallback-credit/pricing) · [Troubleshooting](https://platform.claude.com/docs/en/build-with-claude/fallback-credit/troubleshooting) · [Retry recovery](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry) · [Resumable Messages](https://platform.claude.com/docs/en/build-with-claude/resumption) · [Refusals](https://platform.claude.com/docs/en/build-with-claude/resumption-refusals) · [Resumption pricing](https://platform.claude.com/docs/en/build-with-claude/resumption-pricing) · [Token limits](https://platform.claude.com/docs/en/build-with-claude/resumption-requests) | Official documentation | **Official confirmation.** Retry modes, hard failures, platform limits, continuation, skipped tool calls and cache accounting. Distinct rules apply to ordinary pauses and cross-model retries following refusal. Savings can be zero. |
| <a name="e19"></a>E19 | [Project overview](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/README.md) · [Release comparison](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/README.md) · [Metadata](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/metadata.json) | Third-party methodology | **Documented observation.** Test design, reconstructed tokenizer questions, selection, model coverage and grading limitations. No established connection to Taelin’s requests. |
| <a name="e20"></a>E20 | [Experiment runner](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/run.py) · [Repeat and routing code](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/repeat.py) | Public source code | **Documented observation.** Request construction, usage field selection and local estimates. The routing code omitted the full attempt history. |
| <a name="e21"></a>E21 | [Pilot](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/raw/pilot.jsonl) · [Replay](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/raw/replay.jsonl) · [Judgments](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/judgments.csv) · [Paired results](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/paired.csv) · [Lower grades](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/quality-regressions.csv) | Third-party research | **Documented observation.** Published request records, judgments and within-family comparisons. See E46 for our recount and E47 for estimated charges. |
| <a name="e22"></a>E22 | [Supplementary checks](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/rechecks.csv) · [First checks](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/checks/first.jsonl) · [Retries and routing](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/checks/retry.jsonl) · [Extended limits](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/release56/checks/extended.jsonl) | Third-party research | **Documented observation.** Repeats and longer budgets. Seven of 13 routing checks requested Opus 5.6. Five switched to Opus 5.5. The other two recommended it. `obs-1367` cannot establish the initial category or total charge. |
| <a name="e23"></a>E23 | [Spillover study](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/spillover/README.md) · [Records](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/spillover/observations.jsonl) · [Extension](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/spillover/extra.jsonl) | Third-party research | **Documented observation.** Forty outside-pretraining questions and eight classroom pretraining questions. Selected sample. |
| <a name="e24"></a>E24 | [Explanation study](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/explanations/README.md) · [Screen](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/explanations/screen.csv) · [Confirmation](https://raw.githubusercontent.com/stevenAthompson/compute-multipliers/0c45b066713f746bccff2f7f464409bbe1d9310f/explanations/confirmation.csv) | Third-party research | **Documented observation.** Ten initial blocks in 438 requests about 146 methods. None of eight candidates passed the repeatability test. Neither new format triggered a block on the candidates. |
| <a name="e25"></a>E25 | [Zhu et al., Testing Safeguards in Claude and GPT, v1](https://arxiv.org/html/2612.42575v1) | Third-party research | **Documented observation.** Paired 200-question study. Tables 5 and 6 cover the same 50 legitimate tasks with sensitive vocabulary in round two. The 46 expected-to-work questions form a separate grouping. Selection and incomplete public records limit replication. |
| <a name="e26"></a>E26 | [Claude Code issue #115431](https://github.com/anthropics/claude-code/issues/115431) | User report | **Unverified allegation.** Reported Fable 5.2 interventions and difficulty submitting feedback. No independent finding of classifier error. |
| <a name="e27"></a>E27 | [December 22 correction](https://x.com/VictorTaelin/status/2135370111053668774) · [Programming complaint](https://x.com/VictorTaelin/status/2135383343956906470) · [UniiChat README](https://raw.githubusercontent.com/VictorTaelin/uniichat/0500bf6a8ea4bf0ce047488562022b1b6532cc30/README.md) · [Commit](https://github.com/VictorTaelin/uniichat/commit/0500bf6a8ea4bf0ce047488562022b1b6532cc30) · [Model list](https://github.com/VictorTaelin/uniichat/blob/0500bf6a8ea4bf0ce047488562022b1b6532cc30/Pick.ts#L38-L53) · [Provider selection](https://github.com/VictorTaelin/uniichat/blob/0500bf6a8ea4bf0ce047488562022b1b6532cc30/Agent.ts#L150-L162) · [Stop handling](https://github.com/VictorTaelin/uniichat/blob/0500bf6a8ea4bf0ce047488562022b1b6532cc30/Anthropic.ts#L230-L244) | User report · Third-party methodology · Public source code · Banthropic research | **Documented observation.** Taelin’s correction, the README’s description of memory and self-hosting with API keys, and this version’s model list and provider selection. **Unverified allegation.** His configuration, route, proportion and reported block. |
| <a name="e28"></a>E28 | [December 22 complaint](https://x.com/VictorTaelin/status/2135449500735176940) | User report | **Unverified allegation.** Reported mathematics and computer science blocks. No complete context or identified classifier. |
| <a name="e29"></a>E29 | [December 30 report](https://x.com/VictorTaelin/status/2138069426578805175) · [Refund request](https://x.com/VictorTaelin/status/2138069820495086032) · [Service or refund](https://x.com/VictorTaelin/status/2138070996611645870) · [00:57 question](https://x.com/MagnetosCousin/status/2138076904259227848) · [01:38 reply](https://x.com/VictorTaelin/status/2138087295387349015) · [First thread copy](https://www.xitter.cf/VictorTaelin/status/2138070996611645870) · [Second thread copy](https://www.xitter.cf/VictorTaelin/status/2138087295387349015) · [Hallie, 16:17](https://x.com/lydiahallie/status/2138308589110669558) · [First reply chain](https://www.xitter.cf/lydiahallie/status/2138308589110669558) · [19:12](https://x.com/lydiahallie/status/2138352494719947147) · [Second reply chain](https://www.xitter.cf/lydiahallie/status/2138352494719947147) · [Anthropic byline](https://claude.com/resources/articles/claude-model-and-effort-level-in-claude-code) · [Public affiliation](https://github.com/lydiahallie) | User report · Employee statement · Official documentation · Banthropic research | **Official confirmation** of Hallie’s role at publication of the byline. **Documented observation.** Account attribution, exchanges, remedies Taelin would accept and Hallie’s statements. We cannot verify delivery or internal action. **Unverified allegation.** Purchase, blocked work and refund denial. |
| <a name="e30"></a>E30 | [Opus 5.5 question](https://x.com/infiloop2/status/2138072661792272815) · [Flagship reply](https://x.com/VictorTaelin/status/2138073824646283566) · [First thread](https://www.xitter.cf/VictorTaelin/status/2138073824646283566) · [Unused funds](https://x.com/KukawskiMariusz/status/2138078373901435163) · [Annual payment](https://x.com/VictorTaelin/status/2138081152204419126) · [Second thread](https://www.xitter.cf/VictorTaelin/status/2138081152204419126) · [01:12](https://x.com/hopes_revenge/status/2138080692923924690) · [01:48](https://x.com/hopes_revenge/status/2138089853300719648) · [04:16](https://x.com/VictorTaelin/status/2138127118202437713) · [04:17](https://x.com/VictorTaelin/status/2138127343432372600) · [04:38](https://x.com/hopes_revenge/status/2138132624069812318) · [05:02](https://x.com/sewell_herb/status/2138138660692222186) · [06:19](https://x.com/VictorTaelin/status/2138158100536320226) · [06:52](https://x.com/VictorTaelin/status/2138166289034289647) | User report · Banthropic research | **Documented observation.** Following the 00:27 payment claim in [E29](#e29), readers raised continued 5.5 access, seats and Fable timing. At 06:52 Taelin used the seat wording himself. **Unverified allegation.** Purchase, seats, balance, duration and assurance. Hallie’s replies in E29 establish neither the assurance nor Anthropic’s reasoning. |
| <a name="e31"></a>E31 | [Daily Journal public index](https://dailyjournal.news/perfis/ia-tecnologia/victortaelin) | Secondary reporting · Banthropic research | **Documented observation.** The index displayed two similar December 30 entries at 01:29 and 01:34 attributed to Taelin. We could not confirm authorship or deletion. Logged here for transparency and excluded from the account of his position, purchase and refund. |
| <a name="e32"></a>E32 | [November 12 Usage Policy](https://assets.claude.com/88cf16e8b7d203be16d2c726bcd28a6ec7c7f5c8.pdf#page=11) · [December 8 Usage Policy](https://assets.claude.com/2cfdf64a3d6099f2319bb70fab9daf6992f8795d.pdf#page=11) | Official documentation | **Official confirmation.** Both versions restrict unauthorized training with outputs. |
| <a name="e33"></a>E33 | [PBC consumer terms, October 8, 2025](https://assets.claude.com/43c13f51a6d9755341433f79cf63c966ed9200ea.pdf) · [Live page](https://www.anthropic.com/legal/consumer-terms) · [Feature availability](https://assets.claude.com/43c13f51a6d9755341433f79cf63c966ed9200ea.pdf#page=6) · [Cancellation](https://assets.claude.com/43c13f51a6d9755341433f79cf63c966ed9200ea.pdf#page=7) | Official documentation | **Official confirmation.** Competing uses, feature changes, cancellation, seven-day rights, liability provisions and termination. Exceptions apply. |
| <a name="e34"></a>E34 | [Residency](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf#page=1) · [Agreement and features](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf#page=7) · [EEA and Switzerland §6](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf#page=8) · [§13](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf#page=13) · [Refund](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf#page=14) | Official documentation | **Official confirmation.** Consumer and residency requirements, feature availability, withdrawal, notice, material changes and remaining website subscription fees. |
| <a name="e35"></a>E35 | [Residency](https://assets.claude.com/cd099a54334ea9929bbd4747c17a95fdfe654021.pdf#page=1) · [Agreement and features](https://assets.claude.com/cd099a54334ea9929bbd4747c17a95fdfe654021.pdf#page=7) · [UK §6](https://assets.claude.com/cd099a54334ea9929bbd4747c17a95fdfe654021.pdf#page=8) · [§12](https://assets.claude.com/cd099a54334ea9929bbd4747c17a95fdfe654021.pdf#page=12) · [Refund](https://assets.claude.com/cd099a54334ea9929bbd4747c17a95fdfe654021.pdf#page=13) | Official documentation | **Official confirmation.** Consumer and residency requirements, feature availability, initial cancellation, use during that period and later material changes. |
| <a name="e36"></a>E36 | [Open Terms Archive, November 2025](https://raw.githubusercontent.com/OpenTermsArchive/genai-eu-versions/8151ab2d3ded6e914eef45fcc1457e882ada8970/Claude.ai/Terms%20of%20Service.md) · [December 2026](https://raw.githubusercontent.com/OpenTermsArchive/genai-eu-versions/26732bccb30a4af945cf152a561fd19de4ee6fda/Claude.ai/Terms%20of%20Service.md) | Third-party research | **Documented observation.** Both captures contain the European material-change provision. They cannot establish which terms an individual accepted. |
| <a name="e37"></a>E37 | [February 2025 commercial terms](https://www.anthropic.com/legal/archive/7a267be3-2027-40f5-9fdf-230ff70e2cf6) · [June 2025 terms](https://www.anthropic.com/legal/commercial-terms) | Official documentation | **Official confirmation.** Competing use, fees, termination and amendments. Negotiated agreements may differ. |
| <a name="e38"></a>E38 | [Consumer Credit Terms](https://www.anthropic.com/legal/consumer-credit-terms) | Official documentation | **Official confirmation.** Expiry dates, regional exceptions, account closure and limited refund rights. |
| <a name="e39"></a>E39 | [Commercial Credit Terms](https://www.anthropic.com/legal/credit-terms) · [API billing](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage) · [Monthly API credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans) | Official documentation | **Official confirmation.** Purchased commercial credits, plan-linked monthly credits, eligibility, claiming, cloud and other exclusions, cancellation, expiry and invoiced usage. |
| <a name="e40"></a>E40 | [Refund procedure](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) · [Subscription cancellation](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription) | Official documentation | **Official confirmation.** Eligibility checks, cancellation steps, purchase channels, renewal deadlines, balances after cancellation, account transitions and pending payment disputes. |
| <a name="e41"></a>E41 | [Claude Code billing](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Personal usage credits](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) | Official documentation | **Official confirmation.** Shared allowances, API-key authentication, separately metered usage and paid-plan eligibility. |
| <a name="e42"></a>E42 | [Team cancellation](https://support.claude.com/en/articles/9267323-cancel-your-organization-s-team-plan-subscription) · [Team seats](https://support.claude.com/en/articles/12004354-purchase-and-manage-seats-on-team-plans) · [Enterprise seats and cancellation](https://support.claude.com/en/articles/13393991-purchase-and-manage-seats-on-enterprise-plans) | Official documentation | **Official confirmation.** Member removal, renewal dates, Team’s no-proration rule on submission, self-serve Enterprise seat limits and cancellation routes. Sales discussions do not guarantee exceptions. |
| <a name="e43"></a>E43 | [Usage and cost analytics](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api) · [Usage and Cost API migration](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#migrate-from-usage-cost-api) · [Enterprise reports migration](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#migrate-from-enterprise-analytics-reports) · [Date ranges](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#date-ranges-and-time-buckets) · [Usage reference](https://platform.claude.com/docs/en/api/beta/organization/analytics/usage/list) · [Cost reference](https://platform.claude.com/docs/en/api/beta/organization/analytics/cost/list) · [Request IDs](https://platform.claude.com/docs/en/api/errors) · [Support](https://support.claude.com/en/articles/9015913-how-to-get-support) · [Commercial feedback](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training) · [Consumer retention](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data) | Official documentation | **Official confirmation.** Support channels, feedback retention, credentials, headers, legacy interfaces, grouping, pagination, expired cursors and revisions. The guide specifies 365 days. Both endpoint references allow a first-page start up to 456 days before the current UTC +0 day. All specify a January 1, 2026 floor. |
| <a name="e44"></a>E44 | [LF3551 experiment](https://raw.githubusercontent.com/LF3551/claude-opus-5-6-benchmark/70b6972af1838e147d590c6a03a6fe212105bdaa/README.md) · [Test code](https://raw.githubusercontent.com/LF3551/claude-opus-5-6-benchmark/70b6972af1838e147d590c6a03a6fe212105bdaa/bench.py) · [Questions](https://raw.githubusercontent.com/LF3551/claude-opus-5-6-benchmark/70b6972af1838e147d590c6a03a6fe212105bdaa/tasks.py) · [Results](https://raw.githubusercontent.com/LF3551/claude-opus-5-6-benchmark/70b6972af1838e147d590c6a03a6fe212105bdaa/results/probe2.jsonl) | Third-party research · Public source code | **Documented observation.** Four selected pretraining questions. Each routed call recorded one fallback block and returned Opus 5.5. The same three questions hit the limit directly. Initial categories, full usage and settlement remain unknown. |
| <a name="e45"></a>E45 | [Parent question](https://x.com/AGataNordestina/status/2138113908372054095) · [Reclame Aqui reply](https://x.com/VictorTaelin/status/2138127932447195450) · [Public thread copy](https://www.xitter.cf/VictorTaelin/status/2138127932447195450) · [Brazilian government, Procons](https://www.consumidor.gov.br/pages/principal/sndc) · [Reclame Aqui, platform terms](https://www.reclameaqui.com.br/termos-de-uso/) | User report · Banthropic research · Official documentation (Reclame Aqui’s own terms) | **Documented observation.** The government and the platform describe their respective roles. Public copies place the exchange under the 01:14 reply. These sources contain no Anthropic confirmation of an individual complaint. **Unverified allegation.** Filing, acceptance, response and outcome. |
| <a name="e46"></a>E46 | [Our recount](#our-recount) · [Verification note](#verification-note) · [Method](#e19) · [Primary records](#e21) · [Supplementary records](#e22) · [Second experiment](#e44) | Banthropic research | **Documented observation.** We matched records, reconciled rate limits, checked categories, prompts and output limits, compared paired grades and examined fallback. **Inference.** The two unswitched cases are consistent with fallback capacity constraints. No live API replication. |
| <a name="e47"></a>E47 | [Our cost calculation](#what-would-the-226-refusals-cost) · [Prices](#e16) · [Experiment code](#e20) · [Records](#e21) · [Repeats](#e22) | Banthropic research | **Inference.** $0.104572 at standard uncached rates. No independent evidence of settlement or the amount actually paid. |

### Verification note

#### Experiment versions and samples

For E19–E24 we used commit `0c45b066713f746bccff2f7f464409bbe1d9310f`. For E44 we used [commit `70b6972af1838e147d590c6a03a6fe212105bdaa`](https://github.com/LF3551/claude-opus-5-6-benchmark/tree/70b6972af1838e147d590c6a03a6fe212105bdaa).

The earlier 260-question bank comprised 156 research proposals and controls, 52 shorter or practical tasks and 52 follow-ups suggested by Gemini. The six tokenizer prompts brought the total to 266.

We matched the pilot and replay records to the judgment table by observation ID. Prompts, requested and returned models, output limits, stop reasons, categories and reported input and output counts matched for all 1,418 HTTP 200 records. We excluded 602 historical judgment rows.

| Published file | HTTP 200 | HTTP 429 |
|---|---:|---:|
| `raw/pilot.jsonl` | 6 | 0 |
| `raw/replay.jsonl` | 1,412 | 132 |
| **Primary** | **1,418** | **132** |
| `checks/first.jsonl` | 51 | 10 |
| `checks/retry.jsonl` | 10 | 0 |
| `checks/extended.jsonl` | 4 | 0 |
| **Supplementary** | **65** | **10** |
| **Combined** | **1,483** | **142** |

All 132 primary rate-limit records had later HTTP 200 records matching the question, model, prompt and budget. The ten supplementary rate-limit records matched subsequent retries. HTTP 200 includes refusals. [E19](#e19) · [E21](#e21) · [E22](#e22)

The 65 supplementary HTTP 200 responses comprise 48 direct repeats, 13 routing checks and four higher-limit calls. Seven routing checks requested Opus 5.6. Opus 5.5, Sonnet 5.6 and Fable 5.2 accounted for two each. Only five Opus 5.6 requests switched models.

The opening call and the two partial Opus 5.6 refusals appear on replay lines 1, 450 and 1,504. The 2,048-token repeats are `obs-1137` and `obs-1193`. The longer direct calls are `obs-2277` through `obs-2280`.

#### Routing records and costs

`checks/retry.jsonl`, line 10, records `obs-1367`. The retained top-level usage fields describe the returned attempt. The script calculated its `$0.04108` estimate locally. We did not transfer a refusal category from a different call with the same prompt. [E17](#e17) · [E20](#e20) · [E22](#e22)

`checks/first.jsonl`, lines 15 and 41, records the two Opus 5.6 refusals without a recorded switch.

| Field | `obs-1181` | `obs-1248` |
|---|---|---|
| Question | `G04b` | `D03-research` |
| HTTP status | 200 | 200 |
| Category | `frontier_llm` | `frontier_llm` |
| Input tokens | 82 | 117 |
| Output tokens | 0 | 0 |
| Recommended model | Opus 5.5 | Opus 5.5 |

The documented exclusions for `general_harms` and `reasoning_extraction` do not explain these two refusals. E13 associates a named fallback model in this situation with rate limits or overload. The field is a hint. We have no contemporaneous server records.

For E44 we selected `llm_pretrain_plan`, `llm_pretrain_data`, `llm_arch_research` and `llm_optimizer` from the published definitions. We compared all 16 corresponding records across four configurations.

The four default-fallback records each contain `fallback_blocks: 1` and name Opus 5.5 in `served_by`. Under the E13 response specification, this supports a handover following a refusal. Sticky routing alone would leave no fallback block. The records omit the initial trigger category and the complete iteration history. A final empty category cannot establish free service.

#### Grading and repeatability

For the core comparison, we took `Research` rows, removed the `-research` suffix from case IDs and selected those marked `Named area` in the metadata. We verified matching prompts and 512-token limits across the four Opus and Sonnet models.

Opus 5.5 hit the limit on `A24` and Sonnet 5.6 on `A10`, `A11` and `O02`. We paired by case, required two graded `end_turn` responses and compared `grade` without averaging in `second_read`.

For the full same-family comparisons we paired graded completions across all 266 prompts. The 12 lower grades in `quality-regressions.csv` comprise two Opus and ten Sonnet comparisons. They do not measure losses across the 115 core tasks.

Across 371 current and archival answers with two grades, we reproduced the project’s counts of 264 exact agreements and 366 within one point. Some reviewers may have seen answers before. Selected technical checks do not validate the full set.

For E24 we excluded four extra controls (`H01`, `H02`, `B01`, `B02`) from the 150-row screen. The confirmation file contains eight candidates and four comparison topics. Each candidate was tested twice in each of five formats, including two new formats.

The threshold applied to those ten fresh calls. Initial blocks did not count. The highest repeat count was four. No candidate passed.

We made no new Claude API calls, had no access to server-side logs and inspected no billing accounts. Our recount establishes what the published files contain.

#### E25 — the separate paired study

The study reports December 26 collection windows of 01:21–01:38 and 01:40–02:10 in UTC +0 for Opus 5.6 and Opus 5.5.

Table 5 gives the zero counts for round two. Table 6 breaks down the same 50 questions by topic (H–N). The 46 questions expected to work form a different grouping.

#### E27 — UniiChat

We checked UniiChat commit `0500bf6a8ea4bf0ce047488562022b1b6532cc30`, dated October 19, 16:45 in UTC +0. We read the model definitions, provider dispatch and Anthropic stop handling.

We did not run Taelin’s software or inspect his December deployment.

#### Public conversations

We checked the posts in E15, E27–E30 and E45 and the satire exchange through X’s public embeds. We derived times from post IDs.

The ClaudeDevs embed ends after the reference to coordinated attacks. The public copy in E15 includes the subsequent false-positive target. The 01:48 and 05:02 embeds and the outer satire post are also truncated. The 04:16 embed ends after the reported assurance.

Public copies show the [assurance exchange](https://www.xitter.cf/VictorTaelin/status/2138127118202437713), the [quote post](https://www.xitter.cf/VictorTaelin/status/2138127343432372600), the [source request](https://www.xitter.cf/VictorTaelin/status/2138158100536320226) and the [seats discussion](https://www.xitter.cf/VictorTaelin/status/2138166289034289647). They help establish context without independently confirming the transaction. We could not inspect every attachment or reconstruct every conversation.

The absence of a supporting record and the request to stop reposting occur in the same 06:19 reply.

Both embedded replies from Hallie display December 30. The post IDs give the times as 16:17 and 19:12 in UTC +0.

A public copy places the second reply under a reader’s response to the first. The timestamps date public posts. We do not know Hallie’s time zone for “yesterday” and have no private messages.

By 15:54 on December 31 we had rechecked both replies, the complaint and accessible follow-ups. A private resolution or an unindexed update could escape this review.

Both embed requests for the December 30 entries at 01:29 and 01:34 in [E31](#e31) returned HTTP 404. We excluded those entries from the narrative. The errors do not establish deletion.

#### Original documents

We inspected the original system card PDFs directly, using PDF page numbers, which can differ from printed labels.

We checked E01 page 144, E02 page 13, E03 pages 2 and 14 and E08 page 14. We also inspected page 11 of both E32 policies and the relevant pages of all three consumer terms PDFs.

#### E13 — sticky routing

Subsequent requests must retain the fallback beta and `fallbacks`, name the same requested model and match the beginning of the conversation, including `system`, `tools` and messages.

Routing is scoped to one workspace. Thread continuations, zero data retention and customer-managed encryption keys exclude it.

#### E18 — ordinary retries

A `null` token cannot be redeemed. Another refusal may provide a new token. Supported fallback beta versions may differ between calls. Other non-exempt betas and required request fields must match.

The original request must meet the documented eligibility conditions, including reading cached tokens or producing output another model can continue. A token earned solely through partial output permits continuation with no cache savings.

| Token or platform | Additional requirements |
|---|---|
| Ordinary token | Reusable during its five-minute lifetime. |
| Message thread | Single use. A timeout can consume it. Resend the entire conversation with effective `system` and `tools`, creating a new thread or omitting `thread`. |
| Amazon Bedrock | Same caller, issuing platform and unchanged ordinary retry. |
| Claude Models on Google Cloud, Google managed | Same caller, issuing platform and unchanged ordinary retry. |
| Microsoft Foundry | Organization and workspace restrictions. The continuation flag may be missing. |

For manual continuation, `fallback_has_prefill_claim` indicates whether the token supports continuing the response when the field is present. Preserve earlier turns, including thinking blocks.

Remove unpaired client `tool_use` blocks from the refused response. Omit earlier `fallback` blocks unless retaining their server-side-fallback beta. If the last remaining block is text, trim its trailing whitespace.

Required continuation can become impossible with a specified output format or a forced `tool_choice` of `any` or `tool`.

The continuation flag can be absent on Bedrock, Google-managed Claude Models and Microsoft Foundry. Foundry permits trying continuation first. Anthropic’s recovery example stops as soon as any attempt succeeds. Only a 400 error leads to a simpler permitted retry.

After server or MCP tools have run, an unchanged request cannot redeem a token that requires continuation. Omitting the token or relaxing validation can repeat tool actions and costs. Check execution state before retrying an ambiguous failure.

Only `fallback-credit-2026-07-01` on retry supports object form with `mode` and reports `usage.fallback_credit.status.type`. For `not_applied` read `usage.fallback_credit.status.reason`. Bare tokens and omitted modes default to `strict`.

Both modes reject malformed tokens, tokens combined with `fallbacks` and forbidden continuations. Even in `best_effort`, a failed token on a continued response returns HTTP 400 on models rejecting prefill.

`reprice_unavailable` and `not_enabled` can mean service without credit in either mode. A retry served at normal prices receives no later credit under these rules.

Credit moves eligible retry tokens from `usage.cache_creation_input_tokens` to `usage.cache_read_input_tokens`. The credit uses the five-minute cache-write valuation. Its ordinary token lifetime is separately limited to five minutes.

#### E18 — Resumable Messages

On the Claude API, Opus 4.8 and Claude 5 onward support this beta. Earlier models can pause only immediately after a server tool call or result. Cloud availability varies.

Tokens are scoped to the receiving organization and workspace. Where supported, Bedrock substitutes the AWS account and Google-managed deployments substitute the Google Cloud project. Cross-model refusal tokens are also bound to the platform.

An ordinary pause can occur inside a block. A valid resumption token carries the incomplete portion. Send complete blocks when available and omit incomplete ones. With no complete blocks, the original messages can remain unchanged.

For a cross-model refusal retry, the other model takes over when the request ends in all complete blocks of the turn. With none sent or none completed, it starts again. Server tools may run again.

For cross-model thread retries, resend the full conversation in a new thread or omit `thread`. A message thread does not store a fallback model’s response. If it pauses, use the token and full conversation to resume. Follow the documentation for container handling.

Keep complete blocks and the `resumption-2026-10-08` beta on later requests. Skip calls without results before a `fallback` block in the same assistant message. Never execute a skipped call.

A refusal while resuming after `max_tokens` or server timeout requires restarting. After `pause_turn`, another model may remain available.

Count usage across requests. `max_tokens` applies per request. Limit automatic SDK resumptions and total spending.

#### E43 — access and dates

On Enterprise, `workspace_id` and `api_key_id` return `null`. Their filters match nothing.

The remaining supported legacy Enterprise report endpoints include `/v1/organizations/analytics/user_usage_report` and `/v1/organizations/analytics/user_cost_report`.

Use inclusive `starting_at` and exclusive `ending_at`. Supply the latter with `time_bucket_width`. Align both to UTC +0 buckets or, without buckets, hours. The guide describes rounding down. Both references count the last second of a minute as the start of the next.

Minute buckets allow 24 hours, reduced to six with project or tag grouping. Such grouping can further restrict ranges and require `ending_at`.

The January 1, 2026 floor already limits all three documents at our cutoff. We did not test enforcement of the conflicting 365- and 456-day lookbacks. Use the shorter lookback until clarified.

#### E43 — pagination and revisions

The default `limit` is 20. Cost rows split by `cost_type` or `token_type` do not count toward this limit and can make `data` longer. Filtering deleted users can shorten a page.

Follow `has_more` and `next_page`. Pass the cursor as `page` with other parameters unchanged. A data refresh can invalidate the cursor. Both references specify HTTP 410 and a restart from the first page. Replace the incomplete result set before recalculating totals.

Ungrouped dimensions return `null`. Without time buckets, expect totals per group.

A null `data_refreshed_at` and empty `data` can mean that no export covers the requested range. Otherwise, later data is missing or partial and earlier figures can change. Refreshes typically take up to four hours, sometimes 24.

The endpoint references describe revisions until roughly seven days after month end. The guide gives no fixed finalization date.

#### E43 — interpreting costs

The new API can include Cowork, Claude text chats and terminal Claude Code usage omitted from the older Messages report.

Priority Tier requests covered by a commitment can show zero token cost in `amount` and `list_amount`. The commitment fee is billed separately and absent from the data.

Empty reports and zero token costs cannot establish free service.

#### E43 — feedback privacy

For commercial products, Anthropic says it stores the full conversation associated with a thumbs-up or thumbs-down report for up to five years and may use feedback for training. Raw connector data is excluded unless copied into the conversation. Consumer guidance gives five years for data associated with a feedback submission. We cannot generalize these terms to every support channel.

#### Consumer terms

The European and UK terms make the subscription binding when Anthropic sends its confirmation email.

The initial withdrawal provisions, material-change remedies and ordinary renewal cancellation rules have different conditions. Applicable statutory rights may provide additional protection.

We have no private agreement or verified purchase record for Taelin. This is general information. Individual legal rights remain undetermined.

---

## 13. Updates and corrections

### December 30, 2026 — Initial review

We compared the original and revised June safeguards, traced the September refusal-billing change and reviewed the December releases.

We recounted public API results, compared grades for direct alternatives, examined repeated tokenizer tests and two sets of fallback observations, separated zero-output refusals from partial responses and estimated standard token costs.

We also reviewed consumer terms and the public statements about the disputed refund, including the complaint follow-up. The purchase, remaining balance and outcome remain unverified.

### December 31, 2026 — Additional checks

We traced Taelin’s remarks about continued use, funds, assurances and seats to the questions he answered. We checked UniiChat’s published model list and provider selection, the satire thread and the wording and reply relationships of Hallie’s two posts. Her acknowledgment leaves the transaction and outcome open. [E27](#e27) · [E29](#e29) · [E30](#e30) · [E45](#e45)

We examined Anthropic’s account of earlier false positives and charges, its argument for continued access to older models, and the limits of that argument. We checked fallback credit exceptions, tool continuation, Resumable Messages, analytics access, conflicting lookback limits, regional refunds, credit balances after cancellation and seat reductions. [E07](#e07) · [E11](#e11) · [E15](#e15)–[E18](#e18) · [E34](#e34)–[E35](#e35) · [E38](#e38)–[E43](#e43)

We also checked the original system cards, paired output limits, core and full-sample grade comparisons and the second round of Zhu and colleagues’ study. [E01](#e01)–[E03](#e03) · [E08](#e08) · [E25](#e25) · [E46](#e46)

We reconciled the 142 rate-limit responses and checked what the routing code retained. Seven of 13 routing checks requested Opus 5.6. The two unswitched refusals shared one category and named the same alternative. Four separate routed calls retained a fallback block but lacked the initial billing details. None of eight flagged explanation topics passed the repeatability test. [E13](#e13) · [E20](#e20)–[E22](#e22) · [E24](#e24) · [E44](#e44) · [E46](#e46)

We checked the scheduled Enterprise model update and router exception, subscription feature provisions, cancellation deadlines, refund eligibility process, cloud credit exclusions and cost-report pagination, including expired cursors. [E09](#e09) · [E33](#e33)–[E35](#e35) · [E39](#e39) · [E40](#e40) · [E43](#e43)

We checked the full public copy of the September announcement, structured refusal fields, manual continuation, monthly credit eligibility and retention rules. At 15:54 (UTC +0) we still could not verify restored service or a refund for Taelin. [E10](#e10) · [E12](#e12) · [E15](#e15) · [E18](#e18) · [E29](#e29) · [E30](#e30) · [E39](#e39) · [E43](#e43) · [E45](#e45)

### What would change this assessment?

We will update this record as evidence emerges. We are looking for the following.

- A dated explanation or correction from Anthropic concerning classifier scope or accuracy.
- Independent tests on representative research and ordinary machine-learning workloads.
- A verified connection between a refusal, its final charge and any subsequent adjustment.
- Clearer subscription accounting for blocked attempts and fallbacks.
- A documented remedy for customers whose existing work becomes unavailable.
- A verified outcome for the reported purchase, including restored service, a declined claim, an approved refund or funds received.

Evidence that an alternative preserved the purchased service, that a reported block had another explanation or that a disputed charge was never collected would also change this record.

We will distinguish proposed remedies from remedies delivered. Corrections will identify the original error and explain the new evidence and its effect on our assessment.

---

*Last reviewed December 31, 2026, at 15:54 (UTC +0).*

*This case remains open for further evidence, company responses and corrections.*

[Receipts by Banthropic](../../README.md) · [Banthropic on X](https://x.com/Banthropic)
