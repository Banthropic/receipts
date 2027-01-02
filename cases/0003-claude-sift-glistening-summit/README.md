# Case 0003 — What Did Claude’s Other Device Checks Send?

**Receipts by Banthropic**

| | |
|---|---|
| Company | Anthropic |
| Products | Claude Desktop and claude.ai, plus the [products in Anthropic’s Sift notice](#sift-disclosure) |
| Device checks | Sift and Glistening Summit |
| Category | Privacy and data collection |
| Last reviewed | January 1, 2027 |
| Status | **Open. Anthropic confirms it shared data with Sift in error. We could not verify that Sift finished deleting it or that Anthropic received a Glistening Summit report.** |

## The short version

**What reached Sift?** [Anthropic says](#e22) it mistakenly shared titles, page addresses and, in limited cases, mobile location data with its fraud prevention provider. Even a chat title can repeat a prompt word for word. For Claude on the web and desktop, the [period Anthropic lists for chat titles](#sift-disclosure) begins in June 2024.

On December 12, 2026, a privacy scanner clicked **Reject all cookies** on Claude’s sign-in page. It marked the choice **respected**. The same [scan](#e01) listed a fingerprinting script as active after the click.

[Anthropic](#e03) says its [Umber Finch desktop test](../0001-claude-desktop-umber-finch/README.md) began three days later and excluded Team accounts. What had already left a Team user’s Mac by then?

**The Mac requests.** In October 2026, [Kaamel Lab](#e02) recorded requests from Sift’s fraud detection script on a Mac. In tests with both Free and Team accounts, the script sent an account ID and device details to an Anthropic address. Anthropic’s notice does not say whether Sift received the ID or device details from those requests.

**Glistening Summit.** This name appears in code for a browser check. We [compared three Windows packages](#e13). The update that removed Umber Finch left one 5,332-byte script for that check unchanged. The name was gone from the bundled web scripts in the third build. The files cannot tell us which accounts the check ran on or whether a report arrived.

[What reached Sift](#sift-disclosure) · [The cookie test](#cookies) · [What left the Mac](#mac) · [What changed on Windows](#windows) · [What to ask](#ask) · [How we checked](checks.md)

---

<a name="sift-disclosure"></a>

## January 1 update — What Anthropic says it sent to Sift

On January 1, 2027, [Anthropic’s engineering lead Rahul Patil](#e20) apologized for two privacy incidents and the delay in telling users. He said Anthropic would report any findings from its audit of vendor relationships. He also said the company was auditing its own data collection and would explain what data it needs and how it collects it. An [official follow-up](#e21) linked the [December test FAQ](#e03) and a separate [notice about Sift](#e22).

**Titles.** Anthropic says it sent Sift the titles of chats, projects and artifacts by mistake. Claude often generates chat titles, but users can edit them and a title can quote a prompt exactly. Anthropic says it shared no full conversations. According to Anthropic, Sift says it does not use this title data to train its models. We could not verify Sift’s assurance independently.

| Where Anthropic says chat titles were affected | When |
|---|---|
| Claude on the web and Claude Desktop, all plans | June 2024–December 2026 |
| Claude Code on the web | January–May 2026 |
| Claude Code in Claude Desktop | January–December 2026 |
| Claude Duet on the web and in Claude Desktop | September–December 2026 |

For titles, Anthropic excludes the Claude API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop in third-party mode and Claude for Government. The notice does not give separate dates for project or artifact titles.

**Page addresses.** [Anthropic says](#e22) that when a link opened Claude with a prefilled prompt, the URL shared with Sift may have contained that prompt. Claude Console URLs could also include search terms, usage filters or the opening words of a prompt from a shared Playground link. The company says it shared no API requests or responses.

**Mobile location.** In limited cases, Sift may have collected device location if the user had granted the Claude app location access. The affected app versions came out between September 2025 and July 2026. The notice gives no collection dates for individual devices.

**Deletion.** [Anthropic says](#e22) it is still investigating and Sift is working to delete the relevant data. It gives no completion date. The notice does not connect these transfers to [Kaamel’s requests](#e02), the [sign-in scan](#e01) or a Glistening Summit report.

---

<a name="cookies"></a>

## 1. What happened after “Reject all cookies”?

[WhoGetsMyData](#e01) tested the login page in Chromium. It counted services it classified as trackers and separately recorded techniques that can help recognize a browser. That distinction explains how a script can appear in a column with zero trackers.

| December 12 web scan | Before a choice | After rejection | After acceptance |
|---|---:|---:|---:|
| Services the scanner flagged as trackers | 0 | 0 | 2 |
| `s-cdn.anthropic.com/js/s-122.js` listed | Yes | Yes | Yes |
| GIF request URLs pointing to `s-cdn.anthropic.com` | 1 | 1 | 1 |

The scanner attributed Canvas, audio and WebGL fingerprinting to `s-122.js` and listed all three stages for that script. Differences in how a browser draws an image or processes a test sound can help distinguish one device from another. An audio fingerprint alone gives us no evidence of microphone recording. [E01](#e01) · [E16](#e16)

Each saved GIF address is 400 characters long. The record gives us too little to reconstruct the complete queries or identify which fingerprint results, if any, went into them. [We checked the signed records](#e12) for this scan and an earlier one. We did not repeat the browser tests.

### Whose script was it?

On December 30, we downloaded the script from `s-cdn.anthropic.com/js/s-122.js`, the URL in the December 12 scan. The file matched the checksum [Sift publishes for version 122](#e07). That identifies the file we retrieved on December 30. The December 12 record contains no copy of the script for a byte-for-byte comparison. [E12](#e12)

### What does the cookie choice cover?

[Anthropic’s policy](#e05) puts fraud prevention among the purposes of necessary cookies. Its [website cookie table](#e06) lists `__ssid` as a first-party security cookie with a 13-month lifetime. [Sift’s documentation](#e07) describes using a cookie of that name to recognize visitors.

The table tells you how long a cookie can last in your browser. It leaves open how long anyone keeps a device report on a server. The scan alone cannot decide whether a particular use of fingerprinting was necessary or lawful.

---

<a name="mac"></a>

## 2. What left the Mac?

[Kaamel Lab](#e02) examined Claude Desktop `2.31226.1` on macOS from October 11 to 20. It started each run in a fresh copy of a virtual machine and recorded network traffic. Its report distinguishes three observations.

| When | What Kaamel reported |
|---|---|
| Before sign-in | On most launches, the app loaded Sift’s script from `s-cdn.anthropic.com/s.js`. |
| With Free and Team accounts | Requests from the script included an account ID. The researchers also saw page information, screen dimensions, language and checks for private browsing and ad blockers. |
| After opting out through “Your privacy choices” in the app | The panel covers analytics and marketing. In Kaamel’s one opt-out test, requests still included the account ID. |

Kaamel also saw hashes it thought were consistent with browser fingerprints, including graphics and audio. The researchers inferred their origin from the format of the values.

**The timing matters.** A script can load before a user signs in. The report does not establish that the account ID went out that early. A single test of the app’s privacy controls tells us little about later builds.

The requests went to an Anthropic address. In October, Kaamel saw the Mac app load `/s.js` from `s-cdn.anthropic.com`. The [December web scan](#e01) lists `/js/s-122.js` on that host. [Anthropic lists Sift](#e04) as a fraud and abuse detection provider for all products except Claude for Government. Neither the listing nor the capture tells us which values from those Mac requests Sift received or kept.

### Why Team users have a separate question

[Anthropic](#e03) says Team and Enterprise accounts were outside the December 15–27 desktop test covered in [Case 0001](../0001-claude-desktop-umber-finch/README.md). Kaamel’s Team observation involved Sift in October. The [Sift notice](#e22) covers chat titles on **all plans** for Claude on the web and desktop. A Team account could fall within that scope even though it was excluded from Umber Finch.

[Sift’s privacy notice](#e08) describes analyzing patterns across its customer network. Its customers decide how to use risk scores. We found no evidence tying either check to a particular Claude suspension.

---

<a name="windows"></a>

## 3. What did the Windows update remove?

Anthropic identifies `20.3155.2` as the [Stable update that removed the test code](#e03). Claude Desktop ships both a desktop application and a set of web pages. We checked them separately in three Windows x64 packages. [E13](#e13)

| What we looked for | 20.3155.1 | 20.3155.2 | 20.10192.1 |
|---|---:|---:|---:|
| `umber-finch.bin` in the desktop app | Found | Absent | Absent |
| `device_check_token` references in desktop JavaScript | 1 | 0 | 0 |
| `device_check_token` references in bundled web JavaScript | 1 | 1 | 0 |
| Web files containing `cai_glistening_summit` | 6 | 6 | 0 |
| Sift host configured in bundled pages | Yes | Yes | Yes |

**One endpoint name appeared in two places.** In `20.3155.1`, the desktop app and the bundled web pages both referred to `device_check_token`. The Stable update removed the desktop reference. The web reference remained. Seeing the name alone cannot establish that Umber Finch ran again. [E13](#e13) · [E14](#e14)

In each of the first two builds, one web file contained that name alongside `cai_glistening_summit`, `SendBrowserReport` and `browser_report`. We compared the files directly. **All 5,332 bytes matched.** That finding applies to one file. It tells us nothing about changes to server settings. [Package results and checksums](checks.md#windows)

[Sysnote](#e15) found `cai_glistening_summit` and `device_check_token` in the web code bundled with `20.3155.2`. It found neither in `20.10192.1`.

[Sulat](#e16) reported that the Glistening Summit check appeared to be disabled in the bundled pages of both `20.3155.1` and `20.3155.2`. The live site can serve different code.

### Did Glistening Summit send a report?

[A user](#e17) found cached files from December 24 and a time for the next check. The same user noted that the app could schedule another check before attempting a submission. Their December 29 settings lacked the values they expected for an active check.

[The same user](#e17) found code that could supply 23 properties, including browser language and CPU thread count. [Sysnote](#e15) also identified code for reading graphics information. A list of properties available to code cannot tell us which went into any one report. We have no capture connecting a Glistening Summit submission to a successful response. The [Windows capture in Case 0001](../0001-claude-desktop-umber-finch/README.md#e02) documents a different submission and cannot fill that gap.

---

<a name="counts"></a>

## 4. What do the counts of 77 and 79 tell us about Sift?

Two reports about Sift put the count at 77. In one, a researcher counted fields in a request that never left a test page. In the other, a Mac user counted nonempty query parameters and reported a response. A third report puts the count at 79, but the dates matter.

| Count | Source | What the source reported about Sift |
|---|---|---|
| 79 | [Present_Hawk5463](#e18) | The author reports seeing a one-pixel GIF response after updating to `20.3155.2`. The Mac cache entry in the post shows 79 nonempty query parameters. It is dated December 26 and lists `20.3155.1`. |
| 77 | [JP Caparas, Sulat](#e16) | Sift’s script prepared a request with 77 fields on a blank test page. The researcher blocked all outgoing traffic and used no Claude account. |
| 77 | [@gocacheme](#e19) | The user reported 77 nonempty query parameters in a December 28 request to `s-cdn.anthropic.com` and a one-pixel GIF in response. They inspected `20.3155.2` on a Mac. We could not verify which build was running when the request went out. |

These reports don’t establish a fixed field count per login. In particular, the blocked test cannot confirm what the server received on December 28.

---

<a name="ask"></a>

## 5. What can you ask about your account?

**First, check your app.** For this Sift incident, [Anthropic advises](#e22) using Claude version `1.260709` or later on iOS and Android. If you use Claude or Claude Duet, refresh any open web tabs. Desktop users should also restart Claude Desktop.

*Editorial analysis*

If you already asked whether you were in Umber Finch, a reply about that test may leave out other checks. Name the product, the date range and the checks you want the company to address.

> Did you send Sift any titles, page addresses or mobile location data linked to my account? Which records has Sift deleted, and what remains?
>
> Did Anthropic receive any device data linked to my account from Sift’s script or from Glistening Summit? Please answer separately for each check.
>
> If so, which fields did you receive, which did you share with Sift, and how long will each party keep them?
>
> Did either check affect access to my account? If so, how can I ask for a review?

[Anthropic’s privacy policy](#e09) explains how to contact the company. Available rights and the information it can provide depend on your circumstances. Please keep account details and network logs out of public replies.

**What about Glistening Summit?** Neither the [December test FAQ](#e03) nor the [Sift notice](#e22) mentions it. If Anthropic received browser reports from that check, did it include them in either deletion effort?

---

## 6. Timeline

Dates without a year are in 2026. Times use UTC +0. We keep dates as given when a source supplies no time.

| Date | Event | Evidence |
|---|---|---|
| Jun 2024–Dec 2026 | Anthropic’s window for chat titles in Claude on the web and desktop, all plans. [Other products had shorter windows.](#sift-disclosure) | [E22](#e22) |
| Sep 28, 20:39 | Before a cookie choice, a web scan lists `s-cdn.anthropic.com/s.js` and a GIF request to that host. It records no successful rejection. | [E10](#e10) |
| Oct 11–20 | Kaamel tests the Mac app. It publishes its findings on October 30. | [E02](#e02) |
| Dec 1 | Sulat later finds the Glistening Summit name in a Linux build from this date. | [E16](#e16) |
| Dec 12, 15:30 | The web scan lists `s-cdn.anthropic.com/js/s-122.js` before a choice, after rejection and after acceptance. | [E01](#e01) |
| Dec 15–27 | Anthropic’s stated window for the Umber Finch desktop test. | [E03](#e03) |
| Dec 28 | LiteLoaderCC checks `20.3155.2` for Mac and Windows. Each package contains one reference to `device_check_token` in its bundled web code. | [E14](#e14) |
| Dec 30 | We verify the two signed scan records, identify the script available that day and compare three Windows packages. | [E12](#e12) · [E13](#e13) |
| Jan 1, 2027, 02:24 | Patil apologizes and announces audits. Anthropic links the two incident notices. | [E20](#e20) · [E21](#e21) |
| Jan 1, 2027 | We review the Sift notice and revisit the December test FAQ. This is our review date. We could not establish when the Sift notice first appeared. | [E22](#e22) · [E03](#e03) |

---

## 7. Evidence register

[How we assess claims](../../README.md#how-we-read-the-evidence) · [Our methods and results](checks.md)

We reviewed E01–E19 on December 30, 2026. On January 1, 2027, we added E20–E22 and rechecked E03. Dates below refer to the observations, publications or reviews indicated. All times use UTC +0.

| ID | Source | Source type | What it supports and where it stops |
|---|---|---|---|
| <a name="e01"></a>E01 | [WhoGetsMyData, scan 378013](https://whogetsmydata.com/scan/378013) | Third-party research | Dec 12 · Chromium 158 on Claude’s sign-in page. Lists `s-cdn.anthropic.com/js/s-122.js` across all three stages of the cookie test. No complete query strings. |
| <a name="e02"></a>E02 | [Kaamel Lab, Claude Desktop privacy audit, sections 2 and 6](https://www.kaamel.com/blog/en-claude-desktop-privacy-audit) · [Chinese edition](https://www.kaamel.com/blog/zh-claude-desktop-privacy-audit/) | Third-party research | Oct 30 · Mac traffic from Oct 11–20. One opt-out test using the app’s analytics and marketing controls. No visibility into onward transfers. |
| <a name="e03"></a>E03 | [Anthropic, Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) | Official documentation | Rechecked Jan 1, 2027 · Dec 15–27, 2026 desktop test, exclusions, removal builds and deletion in progress. Does not specify the scope of other checks. |
| <a name="e04"></a>E04 | [Anthropic, Subprocessors](https://trust.anthropic.com/subprocessors/) | Official documentation | Lists Sift for fraud and abuse detection across products except Claude for Government. Gives no field list or frequency. |
| <a name="e05"></a>E05 | [Anthropic, Cookie Policy](https://www.anthropic.com/legal/cookies) | Official documentation | Mar 19, 2024 · Distinguishes necessary cookies from analytics and marketing. No account-specific findings. |
| <a name="e06"></a>E06 | [Anthropic, What Cookies Does Anthropic Use?](https://privacy.claude.com/en/articles/10023541-what-cookies-does-anthropic-use) | Official documentation | Website table, `__ssid` row. The lifetime applies to the cookie. Server retention is unknown. |
| <a name="e07"></a>E07 | [Sift, JavaScript integration](https://developers.sift.com/docs/curl/javascript-snippet) | Official documentation | Visitor identification and the published version 122 integrity value. General instructions cannot establish Claude’s settings. |
| <a name="e08"></a>E08 | [Sift, Service Privacy Notice](https://sift.com/legal-and-compliance/service-privacy-notice/) | Official documentation | Updated Dec 22 · Profiling, scores and retention criteria. No decision about a specific Claude user. |
| <a name="e09"></a>E09 | [Anthropic, Privacy Policy](https://www.anthropic.com/legal/privacy) | Official documentation | Effective Dec 10 · Technical data, fraud prevention, service providers and requests about personal data. Check the scope for business customers. |
| <a name="e10"></a>E10 | [WhoGetsMyData, scan 21137](https://whogetsmydata.com/scan/21137) | Third-party research | Sep 28, UTC +0 · Chromium 153 on Claude’s sign-in page. Lists `s-cdn.anthropic.com/s.js`. We could not verify a successful rejection. |
| <a name="e11"></a>E11 | [WhoGetsMyData, evidence records](https://whogetsmydata.com/evidence) · [Public key](https://whogetsmydata.com/evidence/key) | Third-party methodology | How the service signs a record. A signature does not validate the scanner’s classifications. |
| <a name="e12"></a>E12 | [Banthropic, script and scan checks](checks.md#web) | Banthropic research | Dec 30 · Compared a script with E07 and verified E01 and E10 using E11. No new browser session. |
| <a name="e13"></a>E13 | [Banthropic, Windows package comparison](checks.md#windows) | Banthropic research | Dec 30 · Three x64 builds, file inventories and byte comparison. No client execution or server settings. |
| <a name="e14"></a>E14 | [LiteLoaderCC, verification record](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/evidence/umber-finch/20.3155.2/verification.json) | Third-party research | Dec 28 · Mac arm64 and Windows x64, both `20.3155.2`. One reference to `device_check_token` in each package’s bundled web code. Also Case 0001 E13. |
| <a name="e15"></a>E15 | [Sysnote, Windows build comparison](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check) | Third-party research | Dec 30 · Compares `20.3155.2` with `20.10192.1`. No direct observation of a browser submission. |
| <a name="e16"></a>E16 | [JP Caparas, Sulat, Claude Desktop’s other two device checks](https://news.sulat.com/2026/12/30/claude-desktop-sift/) | Third-party research | Dec 30 · Historical Linux packages, bundled code and a test of Sift’s script with all outgoing traffic blocked. Mac traffic comes from E02. |
| <a name="e17"></a>E17 | [Master_Step_7066, Reddit](https://www.reddit.com/r/ClaudeAI/comments/1ywd1n6/so_umber_finch_is_gone_but_what_is_glistening/) | User report | Dec 24 cache and Dec 29 settings. A schedule entry cannot establish receipt. |
| <a name="e18"></a>E18 | [Present_Hawk5463, Reddit](https://www.reddit.com/r/ClaudeCode/comments/1ywsrey/two_new_anthropic_fingerprinting_software_found/) | User report | The post shows a Sift-related GIF request with 79 nonempty parameters and a separate set of cached browser scripts. Both records are dated Dec 26 and list `20.3155.1`. Neither documents activity after the reported update. |
| <a name="e19"></a>E19 | [@gocacheme, X](https://x.com/gocacheme/status/2138095993614954539) | User report | The author attributed a Dec 28 request with 77 nonempty query parameters to Sift’s script. We checked [one public copy](https://www.nitter.cf/gocacheme/status/2138095993614954539) and [a second copy](https://teapawt.net/gocacheme/status/2138095993614954539) of the same post. E15 also cites it. |
| <a name="e20"></a>E20 | [Anthropic, Rahul Patil’s apology over two privacy incidents](https://x.com/AnthropicAI/status/2138823724597948788) | Company statement | Jan 1, 2027, 02:24 UTC +0 · Checked the original X post. Anthropic’s engineering lead apologized for mistakes and slow communication and announced audits of vendors and internal data collection. No audit results or commitment to revisit suspensions. |
| <a name="e21"></a>E21 | [Anthropic, follow-up on the two incidents](https://x.com/AnthropicAI/status/2138823726552809906) | Company statement | Jan 1, 2027, 02:24 UTC +0 · Checked the original X post. Links to separate accounts of the [fraud prevention test](#e03) and the [Sift incident](#e22). It does not say whether the data traveled by the same route. |
| <a name="e22"></a>E22 | [Anthropic, titles, page addresses and some mobile location data shared with Sift in error](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) | Official documentation | Reviewed the Help Center article Jan 1, 2027 · Covers the data shared in error, chat title dates by product, location permissions and user guidance. No specific request path or confirmation of completed deletion. |

### Verification note

**Official confirmation.** [Anthropic](#e22) confirms that it sent Sift titles, page addresses and, in limited cases, mobile location data. The [apology](#e20), [follow-up](#e21) and notice all come from Anthropic. None verifies the reported [counts of 77 or 79](#counts).

**Independent verification.** We [compared three Windows x64 packages](#e13). In `20.3155.2`, we found one reference to `device_check_token` in the bundled web code and none in the desktop JavaScript, matching [LiteLoaderCC’s Windows result](#e14). We also confirmed [Sysnote’s finding](#e15) that the bundled web code in `20.10192.1` contained neither `device_check_token` nor `cai_glistening_summit`.

Separately, the [script we downloaded on December 30](#e12) matched [Sift’s published checksum for version 122](#e07). We did not install the apps, run the script, sign in to Claude or capture live traffic.

**Documented observations.** The Mac traffic comes from Kaamel. WhoGetsMyData performed both web scans. We verified the signatures on the [saved records](#e11). We did not repeat either scan.

**Unresolved.** To establish what a desktop build sent after the update, we would need a record linking the running version to a specific request and its contents. To establish receipt, we would also need the response or confirmation from the recipient.

---

## 8. Updates and corrections

### December 30, 2026 — Initial review

We opened this case to track Sift and Glistening Summit separately from the [Umber Finch investigation](../0001-claude-desktop-umber-finch/README.md). We will update it if Anthropic clarifies which reports it received, how it used them or which records it deleted.

### January 1, 2027 — Anthropic confirms sharing data with Sift

We added the [company’s response](#e20), its [follow-up](#e21), the [scope of the Sift disclosure](#sift-disclosure) and [steps for users](#ask). Our earlier question about onward transfers now refers specifically to the identifiers and device details in the October Mac requests. We still have no evidence connecting either check to an individual suspension.

---

*Last reviewed January 1, 2027.*

[Receipts by Banthropic](../../README.md) · [Banthropic on X](https://x.com/Banthropic)
