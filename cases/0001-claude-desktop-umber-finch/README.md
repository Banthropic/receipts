# Case 0001 — What Did Claude Desktop Send During the Umber Finch Test?

**Receipts by Banthropic**

| | |
|---|---|
| Company | Anthropic |
| Product | Claude Desktop |
| Category | Privacy and data collection |
| Test period reported by Anthropic | December 15–27, 2026 · [E16](#e16) |
| macOS code review by LiteLoaderCC | December 24, 2026 · [E03](#e03) |
| Initial editorial review | December 28, 2026 |
| Last reviewed | January 1, 2027 |
| Status | **Open. Anthropic says the test is off and deletion is underway. The contents of the encrypted block and any effects on individual accounts remain unverified.** |

## The short version

[Anthropic](#e16) says its fraud prevention test reached fewer than 10% of the Free, Pro, Max and Ultra accounts that used Claude Desktop from December 15 to 27, 2026. The company has described the kinds of data it collected and says deletion is underway, except where the law requires retention.

What left one Windows computer during the test? Two often-cited numbers come from different parts of the investigation into **Umber Finch**.

**20 readable fields** appeared in a live Windows submission recorded by LiteLoaderCC. The app also sent a hardware-key proof and an encrypted block. The server acknowledged the submission. The researchers could not establish the full contents of that block.

**136 fields** appeared in memory when the researchers ran the component in an isolated test process. The output matched the size of the live block. So did the output from a test with artificial data.

On January 1, 2027, [Anthropic’s engineering lead apologized](#privacy-response) and said the company was auditing its vendors and its own data collection. We still don't know what was in the encrypted block, whether a report affected anyone's access or when deletion will be complete.

[Anthropic's explanation](#e16) · [Live capture and offline experiment](#e02) · [Osmani's account](#e06) · [Package checks](#e08)

---

## 1. What is Umber Finch?

LiteLoaderCC researchers found a file called `umber-finch.bin` in Claude Desktop. They traced how the surrounding code could ask for information about the computer running the app.

In the builds they examined, server settings, account type and organization policies could affect whether a check ran. The researchers found a setting for usage statistics but [no separate user control for the device check](#e11).

[Sulat](#e08) found `umber-finch.bin` in the macOS, Windows and Linux builds of Claude Desktop `20.3155.1`. In a [follow-up](#e17), Sulat's JP Caparas reported that the Linux installer already contained the file. The binary's presence alone cannot tell you whether the app requested permission to run a check.

[Anthropic's FAQ](#e16) refers to “a file named Umber Finch” without giving an extension or path. Anthropic says Claude Desktop created the file when it asked the server for permission to run the check, before collecting any data. The company says finding that file does not mean the check ran or that the app collected data.

[Caparas writes](#e17) that the app can also save settings files with similar names. We could not establish whether Anthropic meant `umber-finch.bin`, a settings file or something else.

**Finding `umber-finch.bin` or a similarly named file does not, by itself, show that the app ran a check or sent a report.**

**Evidence — Third-party research · Official documentation**

- [Desktop privacy guide, version-specific reference](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/desktop-privacy-guide.md)
- [Technical analysis of Claude Desktop](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/claude-desktop-risk-control.md)
- [Research summary in English](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/README.en.md)
- [Field reference and account conditions](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/field-reference.md)

---

## 2. What information could it access?

Code review identified checks that Claude Desktop could request. In a separate offline test on Windows, researchers recorded the system queries that the component made. The table combines both kinds of findings across several builds. For the categories Anthropic says it actually collected, see [its account of the test](#e16).

| Category | Examples identified in the research |
|---|---|
| Device identifiers | Windows machine identifiers, hardware profile identifiers |
| Hardware | Processor, memory, graphics hardware, storage and firmware information |
| System activity | Uptime, idle-time ranges, screen-lock status, remote-session indicators |
| Security configuration | Secure Boot, Windows Defender status, disk-encryption settings |
| Network configuration | Network interfaces, IP information, DNS configuration, listening ports |
| User environment | Local usernames, administrator names, selected environment information |
| Software environment | Loaded modules, debugging indicators, virtualization indicators |
| Input activity | Five-second counts of certain key or mouse-button presses in the main window, depending on the build |

For the narrower question of what researchers saw leave one computer, see [the Windows capture](#e02).

**Evidence — Third-party research**

[Windows analysis](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/device-check-umber-finch-conclusions.md) · [Platform comparison](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/claude-desktop-risk-control.md) · [English field reference](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/field-reference.md)

---

## 3. Could the counter read what people typed?

**The code review found a way to count events. The researchers found no sign that this counter read typed text or tracked the pointer's position.**

The researchers describe a counter called `d177`. When requested, it could count events in Claude Desktop's main window over five seconds.

| Platform | Version | What the researchers found in the code |
|---|---|---|
| macOS | `19.39161.7` | The counter includes key presses and mouse-button presses. |
| Windows | `19.39161.4` | The corresponding counter includes mouse-button presses only. |

Five seconds is the counting window. It tells us nothing about how often the app sent a report. The cited analysis also provides no evidence of the counter monitoring other applications.

These findings come from static analysis. They leave open whether the counter ran for a particular account or whether Anthropic received the counts.

**Evidence — Third-party research**

[Platform comparison](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/claude-desktop-risk-control.md) · [Description of the input counter](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/field-reference.md)

---

## 4. What actually left the computer?

![One Windows submission contained 20 readable fields, a hardware-key proof and an encrypted block. A separate offline test produced 136 fields in memory. Even synthetic inputs produced 8,291 bytes, so size alone cannot reveal the contents of the live block.](assets/windows-capture-and-offline-test.svg)

*Graphic by Banthropic · [LiteLoaderCC’s Windows report](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/device-check-umber-finch-conclusions.md) · [E02](#e02)*

Four numbers describe different stages of the research.

| Number | What it represents | Where it was observed |
|---:|---|---|
| **26** | Checks requested by Anthropic's server | A recorded Windows session |
| **20** | Fields in the directly readable facts section of the submitted report | The same Windows session |
| **153** | System queries made by the component | A separate offline experiment |
| **136** | Fields assembled in the experimental report | The offline experiment |

### The live observation

LiteLoaderCC dates its Windows capture to December 25. In Claude Desktop `20.3155.1`, the server requested 26 checks. The researchers recorded the client's submission and an HTTP 204 response.

The researchers distinguished 20 fields in the readable `r` section from a hardware-key proof (`k`) and an encrypted block (`n`). A successful response tells us the server acknowledged the submission. It does not tell us how Anthropic processed or stored it.

### The offline experiment

The researchers separately ran the component outside the normal Claude Desktop application, using a test process and some placeholder inputs.

It issued 153 system queries and assembled a report containing 136 fields in memory.

Some values reflected the test process itself. The 153 queries were local calls. Neither figure counts network requests.

### Why the matching size matters

The encrypted block in the live submission measured 8,291 bytes after the researchers removed its base64url encoding. The offline test produced the same length. Then they substituted artificial answers for every query.

**The output still measured 8,291 bytes.**

That control rules out using length alone to identify the contents. We cannot say that all 136 fields reached Anthropic in the live session. We also cannot treat the 20 readable fields as the whole submission.

**Evidence — Third-party research**

[Windows report, sections 4, 6 and 10](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/device-check-umber-finch-conclusions.md) · [Researcher's English account](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/README.en.md)

---

## 5. What did Anthropic say?

### The company's explanation

In a [Help Center article](#e16) we reviewed on December 29, Anthropic says it tested a way to detect accounts created in bulk for resale. The company says it has since disabled the test for everyone.

**Who was in scope?** According to Anthropic, the test ran from December 15 to 27 and reached fewer than 10% of the accounts using Claude Desktop across the Free, Pro, Max and Ultra plans combined. A personal account on a work device could qualify. Anthropic excludes Team, Enterprise and API accounts, Claude Code in the terminal, third-party Claude deployments and Claude for Government.

<a name="desktop-data"></a>

**What did it collect?** [Anthropic](#e16) says the data from the desktop test varied by device and included the seven categories below. The article gives no field-by-field breakdown of any individual report.

![Anthropic lists seven categories for the desktop test. The data varied by device. The table below gives examples for each category.](assets/desktop-data-categories.svg)

*Graphic by Banthropic · [Anthropic’s Help Center](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · [E16](#e16)*

| Category | What Anthropic says it collected |
|---|---|
| Device identifiers | Machine IDs, hardware serial numbers and public keys from the device's security chip (TPM). See the hashing exception below for an app-generated public key. |
| Hardware | CPU, memory, graphics card and disk model |
| System and security | Operating system version and the status of disk encryption and antivirus software |
| Network | Type of connection, including whether the device used a VPN or proxy |
| Regional settings | Time zone, language and country |
| Device setup | Whether the computer was accessed remotely or was managed by a school or employer |
| Specific tools | Whether certain tools were present, including tools that disguise a device's identity |

**When were identifiers hashed?** Anthropic says the app hashed device identifiers on the computer before sending the report. The one exception was a public key the app generated. Anthropic says it hashed that key before storage.

**What could the code do?** Anthropic acknowledges that the code could access more data than the test collected. It says the test did not read chats, documents or what users typed.

**Could the check control a user's computer?** Anthropic's [FAQ](#e16) answers no and adds, “The check only collected the information described above.” The article does not say whether the [five-second counter](#e03) ran or whether any report included its counts.

**What happens to the data?** Anthropic says deletion is underway, except where the law requires it to retain data. We have no independent confirmation that deletion is complete.

**Evidence — Official documentation**

[Anthropic, Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

### Addy Osmani's posts on December 27 and 28

Addy Osmani works on Claude Code at Anthropic. We checked the two posts below through coverage by The Next Web and Sysnote. The times refer to the original posts on X.

**December 27, 19:55 UTC +0.** [Osmani](https://x.com/addyosmani/status/2137276318526148657) said Anthropic had switched off an experiment involving a subset of Claude Desktop accounts. Its purpose, he said, was to detect account farms and unauthorized resellers. He said it excluded chat content and that Anthropic would explain the mechanism if it adopted the check as an anti-abuse measure.

**December 28, 02:38 UTC +0.** In a [follow-up](https://x.com/addyosmani/status/2137377593381032216), Osmani said he had no role in making the changes. He described pushing to disable them as soon as he learned of them and asking for higher standards in the future.

The posts document Osmani's account of the shutdown and his role. The Help Center article gives the company's account of collection and deletion.

**Evidence — Employee statement · Secondary reporting**

- [Osmani's professional biography](https://addyosmani.com/)
- [The Next Web's coverage of both responses](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic)
- [Sysnote's account and source references](https://sysnote.net/news/claude-desktop-s-hidden-umber-finch-device-check-anthropic-s-addy-osmani-says-th)

### Osmani's apology on December 29

**December 29, 05:27 UTC +0.** [Osmani](https://x.com/addyosmani/status/2137782466043654191) apologized for the lack of transparency around what he called a “system fingerprinting check” in the Claude apps.

He acknowledged that the code was broader than necessary and that the change should not have shipped as it did. He said Anthropic was strengthening its review of changes before release and would look for ways to make future fraud prevention tests more transparent.

Osmani reiterated that the tests were off for everyone. His post did not say what the [encrypted block](#e02) contained, how users could check whether their accounts were included or whether deletion was complete.

**Evidence — Employee statement** · [E18](#e18)

We could not read the original post directly on X. We checked the English text reproduced by [Impress Watch](https://www.watch.impress.co.jp/docs/news/2168731.html) against a [public copy of the post](https://www.nitter.cf/addyosmani/status/2137782466043654191).

<a name="privacy-response"></a>

### Anthropic’s January 1 response

**January 1, 2027, 02:24 UTC +0.** In a [post from Anthropic](#e20), engineering lead Rahul Patil apologized for mistakes in two privacy incidents and for taking too long to tell users. He said Anthropic was auditing its relationships with all vendors and would report any findings from that audit.

Anthropic was also auditing its own practices and ending unnecessary data collection, Patil said. He pledged to explain what data the company needs and how it collects it. He also said Anthropic would publish privacy principles and was investing more in staff and infrastructure.

[Anthropic’s follow-up](#e21) linked two Help Center articles. The statement that the check did not read chats, documents or typed text applies to the [December test](#e16). The [other article](#e22) describes sending titles and other data to Sift in error. A chat title can contain a user’s exact words. [Case 0003](../0003-claude-sift-glistening-summit/README.md#sift-disclosure) covers who may have been affected.

The posts give no audit results. They do not confirm that deletion is complete or promise to review past account suspensions. Neither article identifies the contents of the [Windows report’s encrypted block](#e02).

---

## 6. Has the component been removed?

Anthropic says it switched off the test for everyone. To remove the inactive code from a device, the company advises updating the desktop app.

### Which version should I check?

[Anthropic lists a different version for each release channel](#e16).

| Desktop release channel | Version Anthropic identifies for removal |
|---|---|
| Stable (default) | `20.3155.2` |
| Latest | `20.9373.0` or later |
| Staggered | `19.39161.8` or later |

### What did researchers find in the installers?

The two investigations below checked for `umber-finch.bin` in specific packages. Neither covered `20.9373.0` on the Latest channel.

| Claude Desktop version | Packages examined | What the source reports |
|---|---|---|
| `20.3155.1` | macOS, Windows and Linux | Sulat found `umber-finch.bin` in all three. [E08](#e08) |
| `19.39161.8` | macOS, Windows and Linux | Sulat reported the file missing in its December 28 update. [E08](#e08) |
| `20.3155.2` | macOS arm64 and Windows x64 | LiteLoaderCC recorded `umberFinchBinPresent: false` for both packages on December 28. [E13](#e13) |
| `20.3155.2` | macOS, Windows and Linux | In its December 29 update, Sulat reported the file missing from all three packages. [E08](#e08) |

LiteLoaderCC, the team behind the Windows capture, inspected two packages of `20.3155.2`. The Linux finding for that version comes from Sulat's separate inspection.

**The shutdown, the software update and the fate of existing data are separate questions.** Inspecting a package can establish which files it contains. It cannot tell us when Anthropic disabled the check on its servers or whether it deleted earlier reports.

**Evidence — Official documentation · Third-party research**

[Anthropic's release channels](#e16) · [LiteLoaderCC inspection record](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/evidence/umber-finch/20.3155.2/verification.json) · [Sulat's package comparison](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)

### Why does a device check still appear in the web code?

The Windows x64 package for `20.3155.2` no longer contained `umber-finch.bin`. One script in the bundled web pages still referred to the `device_check_token` API endpoint. That script was part of a browser check called Glistening Summit. The reference alone cannot establish that Umber Finch ran again. [E13](#e13) · [E19](#e19)

[Case 0003](../0003-claude-sift-glistening-summit/README.md#windows) examines that script and the separate evidence about Sift.

### What about phones?

[Anthropic](#e16) says its iOS and Android apps contained code for a similar test. It says it has stopped the checks, is deleting the associated data and plans to remove the code in app updates. The desktop version numbers above do not apply to phones.

For the separate Sift incident, see [Anthropic’s mobile version advice in Case 0003](../0003-claude-sift-glistening-summit/README.md#ask). That advice does not identify the build that removes the mobile test code.

---

## 7. What does the privacy policy say?

We reviewed the version of Anthropic's privacy policy effective December 10, 2026. Its opening paragraph says that separate customer agreements govern content Anthropic processes on behalf of its business customers. The exclusion covers that content. It does not settle which rules applied to a particular device report.

The policy describes device and connection data, including identifiers, operating systems, network information and IP addresses. It lists fraud prevention, investigation of abuse and security among the purposes for processing data. Its retention section describes general criteria for how long to keep information.

We found no reference to Umber Finch, a list of its checks or a retention period specific to this experiment in the policy. [Anthropic's separate explanation](#e16) describes deletion and a limited legal exception. Neither document establishes what happened to a particular report or whether its use complied with applicable law.

**Evidence — Official documentation**

[Anthropic's policy for individuals](https://www.anthropic.com/legal/privacy) — See the opening scope statement, collection (§1), purposes (§2), rights (§4) and retention (§6).

---

## 8. What remains unanswered?

[Anthropic's list](#desktop-data) describes what the company says it collected across the desktop test. It does not identify the fields in any one report. The company also describes a similar test on iOS and Android without listing the data collected on each platform.

### Was my account included?

The [FAQ](#e16) gives the dates, names the four personal plans and says the test reached fewer than 10% of accounts using Claude Desktop across those plans. How did Anthropic select accounts? How many did it check, and how can users find out whether theirs was one of them?

### What crossed the network?

Which values stayed on the device? What was in the encrypted block of the [recorded Windows submission](#e02)?

The [code review](#e03) found a way to count key or mouse-button presses over five seconds without reading what people typed. The events counted varied by build. Anthropic's list does not mention those counts. Did the counter run during the test? If so, did any report include the counts?

### What happened after receipt?

Could Anthropic link results to an account across sessions? When will deletion be complete? What, if anything, must it retain under the legal exception, and for how long?

If Anthropic received any Glistening Summit browser reports, did its [deletion effort](#e16) cover those too?

### Could a user challenge an error?

Did the results affect access, identity checks or suspensions? If so, how can someone ask for a review? What notice and controls would users have if Anthropic brought the check back?

A user raised related questions in [Claude Code issue #121066](https://github.com/anthropics/claude-code/issues/121066). The issue records a community request for answers. Hosting it on Anthropic's GitHub does not imply that the company endorses the claims in it.

---

## 9. What can users do?

If you are concerned about whether your account was involved, there are a few practical steps available.

### Check your application version

Check your release channel and compare your version with [Anthropic's list](#e16). Anthropic says desktop updates are automatic unless you use Linux or your organization manages updates. On Linux, follow its instructions for your installation method. If your organization manages updates, ask your IT team about the installed version.

**Found `umber-finch.bin` or a similarly named file?** The name alone cannot tell you whether your account was checked. [Anthropic says](#e16) the file it describes can be present even if the check never ran.

**No matching file?** An update may have removed `umber-finch.bin`. [Sulat found](#e08) it in `20.3155.1` but not in `20.3155.2` or `19.39161.8`. Its absence today cannot rule out a check during the test.

### Ask about your information

Anthropic says you do not need to request deletion of the test data. If you want to ask about your own account, its privacy policy provides a contact address for personal data requests.

Depending on your circumstances and applicable law, you may be able to request information about the personal data associated with your account.

> Was my account included in the Claude Desktop device-check test known as Umber Finch?
>
> If so, what did you collect from my device, how did you use it, and has it been deleted? If anything remains, why and for how long?
>
> Did any results contribute to decisions affecting my account?

Anthropic may require identity verification. The information it can provide may be subject to applicable conditions and exceptions.

[Anthropic Privacy Policy — Rights and Choices](https://www.anthropic.com/legal/privacy)

Please direct personal information requests to Anthropic through its official channels.

Do not send account information, diagnostic logs, or private documents to Banthropic.

---

## 10. Our assessment

*Editorial analysis*

Preventing unauthorized account resale is a legitimate operational concern. Companies providing paid services have reasons to investigate fraud and abuse.

Users also have reasons to ask what an application is examining on a computer they own.

Anthropic has described the test and acknowledged that the code could access more than it collected. That distinction matters to anyone who installed the app.

**What could the software access, what did Anthropic actually collect, and what happened to that information?**

The public record now answers parts of all three questions. A useful next step would be a field-by-field explanation of a report, including whether it contained input counts. Users also need a way to find out whether a check affected their access and how to challenge a mistake.

We will track any findings Anthropic reports from its [audit of vendor relationships](#e20). We will also check whether deletion is complete, what data Anthropic must keep by law and whether it used Umber Finch reports to make decisions about individual accounts.

---

## 11. Timeline

Times use UTC +0. Dates without times follow the source. The test dates come from Anthropic. We checked its [Help Center article](#e16) on December 29, 2026, and again on January 1, 2027.

| Date | Development | Source |
|---|---|---|
| Dec 10, 2026 | The policy reviewed here takes effect. | [E05](#e05) |
| Dec 15 | The desktop test begins, according to Anthropic. | [E16](#e16) |
| Dec 24 | LiteLoaderCC dates its review of macOS `19.39161.7` to this day. | [E03](#e03) |
| Dec 25 | The first Windows report describes the code in `19.39161.4`. | [E01](#e01) |
| Dec 25 | The team records a live Windows submission on `20.3155.1` and runs separate offline tests. | [E02](#e02) |
| Dec 26 | The revised report documents the capture and the artificial-data control. | [E02](#e02) |
| Dec 27 | The test ends, according to Anthropic. | [E16](#e16) |
| Dec 27, 19:55 | Osmani says Anthropic turned off the test. | [E06](#e06) |
| Dec 28, 02:38 | Osmani describes his role and response. | [E07](#e07) |
| Dec 28 | Sulat reports that the file is absent from `19.39161.8`. | [E08](#e08) |
| Dec 28 | A community member asks Anthropic to explain the experiment. | [E10](#e10) |
| Dec 28 | LiteLoaderCC records the file's absence in two packages of `20.3155.2`. | [E13](#e13) |
| Dec 29 | Sulat updates its comparison to include `20.3155.2` on macOS, Windows and Linux. | [E08](#e08) |
| Dec 29 | Sulat reports that the Linux installer for `20.3155.1` already contained `umber-finch.bin` and describes similarly named settings files. | [E17](#e17) |
| Dec 29 | We review Anthropic's description of the test, the software updates and the deletion effort. | [E16](#e16) |
| Dec 29, 05:27 | Osmani apologizes for the lack of transparency and says Anthropic is strengthening its review of changes before release. | [E18](#e18) |
| Dec 30 | We find the `device_check_token` reference in a Glistening Summit script bundled with Claude Desktop `20.3155.2` for Windows. | [E19](#e19) |
| Jan 1, 2027, 02:24 | Patil apologizes and describes the audits. Anthropic links the December test and the Sift disclosure as two separate incidents. | [E20](#e20) · [E21](#e21) |
| Jan 1, 2027 | We revisit the test FAQ and review the Sift notice. Neither article gives a date for completed deletion. | [E16](#e16) · [E22](#e22) |

---

## 12. Evidence register

[How we classify sources and assess claims](../../README.md#how-we-read-the-evidence)

First reviewed December 28, 2026. Updated December 29 and 30, 2026, and January 1, 2027. Times use UTC +0. Revision dates refer to the linked commits. For documents that change, we identify the version or part used where available.

| ID | Source | Source type | What it supports and where it stops |
|---|---|---|---|
| <a name="e01"></a>E01 | [LiteLoaderCC, first Windows report](https://github.com/LiteLoaderCC/LiteloaderCC/blob/9e252a2eb262284bcd5eb833b4788c7b44201064/docs/device-check-umber-finch-conclusions.md) | Third-party research | Dec 25 · Static analysis of `19.39161.4`. No live submission in this early report. |
| <a name="e02"></a>E02 | [LiteLoaderCC, revised Windows report](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/device-check-umber-finch-conclusions.md) | Third-party research | Dec 26 revision · One live capture on `20.3155.1` and separate offline tests. No full plaintext for the live block. |
| <a name="e03"></a>E03 | [LiteLoaderCC, platform comparison](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/claude-desktop-risk-control.md) | Third-party research | Dec 24 macOS review, Dec 26 revision · Counter code in macOS `19.39161.7` and Windows `19.39161.4`. Execution on a particular account is unknown. |
| <a name="e04"></a>E04 | [LiteLoaderCC, English field reference](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/field-reference.md) | Third-party research | Dec 26 revision · Summarizes the research across builds. No single list of transmitted fields. |
| <a name="e05"></a>E05 | [Anthropic, Privacy Policy](https://www.anthropic.com/legal/privacy) | Official documentation | Effective Dec 10 · Scope, collection, purposes, rights and retention. No experiment-specific schedule found. |
| <a name="e06"></a>E06 | [Addy Osmani, first post](https://x.com/addyosmani/status/2137276318526148657) | Employee statement | Dec 27, 19:55 UTC +0 · Purpose, scope, chat content and reported shutdown. Checked via E09 and E14. |
| <a name="e07"></a>E07 | [Addy Osmani, follow-up](https://x.com/addyosmani/status/2137377593381032216) | Employee statement | Dec 28, 02:38 UTC +0 · His role and response. Checked via E09 and E14. |
| <a name="e08"></a>E08 | [Sulat, package inspection](https://news.sulat.com/2026/12/28/claude-desktop-device-check/) | Third-party research | Dec 28–29 updates · Sulat reports `umber-finch.bin` present in `20.3155.1` and absent from `19.39161.8` and `20.3155.2` on macOS, Windows and Linux. No server-side evidence. |
| <a name="e09"></a>E09 | [The Next Web, coverage of both posts](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic) | Secondary reporting | Quotes Osmani and discusses the research. The quotations support attribution only. |
| <a name="e10"></a>E10 | [Claude Code issue #121066](https://github.com/anthropics/claude-code/issues/121066) | Community submission | Dec 28 · Questions raised by a user. No company finding. |
| <a name="e11"></a>E11 | [LiteLoaderCC, desktop privacy guide](https://github.com/LiteLoaderCC/LiteloaderCC/blob/c07c526dc26f552ebe30d244007f2c03a882c8c9/docs/desktop-privacy-guide.md) | Third-party research | Dec 26 revision · Researchers found no separate user control for the device check in the builds examined. Other builds may differ. |
| <a name="e12"></a>E12 | [LiteLoaderCC, English summary](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/README.en.md) | Third-party research | Dec 28 revision · Explains the Windows tests and package changes. Same project as E02. |
| <a name="e13"></a>E13 | [LiteLoaderCC, package verification record](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/384a163e14c9ee3724a04c7a1554b7a73936c80f/evidence/umber-finch/20.3155.2/verification.json) | Third-party research | Dec 28 · `20.3155.2` on macOS arm64 and Windows x64. One web reference to `device_check_token` in each. No Linux result or deletion evidence. |
| <a name="e14"></a>E14 | [Sysnote, statements and references](https://sysnote.net/news/claude-desktop-s-hidden-umber-finch-device-check-anthropic-s-addy-osmani-says-th) | Secondary reporting | Reproduces and summarizes the posts in E06–E07. Shares its underlying sources with E09. |
| <a name="e15"></a>E15 | [B1anYu, Claude for Android](https://github.com/B1anYu/claude-telemetry-audit/blob/c0e422cc45d986b1993545eab197e2fb09176716/telemetry/android.md) | Third-party research | Primarily a code review of Claude for Android `1.260930.20`. The researcher also tested the app in an emulator on Oct 6. This study cannot establish desktop behavior or the dates of Anthropic's mobile test. |
| <a name="e16"></a>E16 | [Anthropic, Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) | Official documentation | Reviewed Dec 29, 2026 and Jan 1, 2027 · Dates, scope, [seven desktop data categories](#desktop-data), identifier hashing, file creation, shutdown, release channels, mobile checks and deletion in progress. The FAQ says the check could not control a computer and collected only the information described in the article. No individual reports, account-level records, mobile field list or confirmation of completed deletion. |
| <a name="e17"></a>E17 | [Sulat, Anthropic explains Claude Desktop's hidden device check](https://news.sulat.com/2026/12/29/anthropic-device-check-explained/) | Third-party research | Dec 29 · Found `umber-finch.bin` in the Linux installer for `20.3155.1`. Checked `20.3155.2` and `19.39161.8` on macOS, Windows and Linux. The suggestion that the FAQ refers to a similarly named settings file remains unconfirmed. |
| <a name="e18"></a>E18 | [Addy Osmani, public apology](https://x.com/addyosmani/status/2137782466043654191) | Employee statement | Dec 29, 05:27 UTC +0 · Checked via [Impress Watch](https://www.watch.impress.co.jp/docs/news/2168731.html) and a [public copy](https://www.nitter.cf/addyosmani/status/2137782466043654191). Osmani apologized for the lack of transparency, acknowledged that the code was too broad and said Anthropic was strengthening pre-release reviews. We have not independently verified any changes to Anthropic's review process. The post does not describe specific review procedures, identify affected accounts or confirm that deletion was complete. |
| <a name="e19"></a>E19 | [Banthropic, Case 0003, Windows package comparison](../0003-claude-sift-glistening-summit/checks.md#windows) | Banthropic research | Dec 30 · Windows x64. In `20.3155.1`, we found `device_check_token` in both desktop and bundled web JavaScript. In `20.3155.2`, only the web code contained that name. We found no match in either set of files in `20.10192.1`. These results provide no evidence of a new submission. |
| <a name="e20"></a>E20 | [Anthropic, Rahul Patil’s apology over two privacy incidents](https://x.com/AnthropicAI/status/2138823724597948788) | Company statement | Jan 1, 2027, 02:24 UTC +0 · Checked the original X post. Anthropic’s engineering lead apologized for mistakes and slow communication and announced audits of vendors and internal data collection. No audit results or commitment to revisit suspensions. |
| <a name="e21"></a>E21 | [Anthropic, follow-up on the two incidents](https://x.com/AnthropicAI/status/2138823726552809906) | Company statement | Jan 1, 2027, 02:24 UTC +0 · Checked the original X post. Links to separate accounts of the [fraud prevention test](#e16) and the [Sift incident](#e22). It does not say whether the data traveled by the same route. |
| <a name="e22"></a>E22 | [Anthropic, titles, page addresses and some mobile location data shared with Sift in error](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) | Official documentation | Reviewed the Help Center article Jan 1, 2027 · Describes a separate incident. It cannot identify the fields in an Umber Finch report. |

### Context and attribution

- [Osmani's biography](https://addyosmani.com/) identifies his role at Anthropic. It cannot establish the details of the test.
- [Banthropic on X, Dec 27 at 16:44 UTC +0](https://x.com/Banthropic/status/2137228106595549318) · [Public copy](https://teapawt.net/Banthropic/status/2137228106595549318). Our earlier satire is included for the clarification below. It carries no weight as technical evidence.

### Verification note

E01–E04 and E11–E13 come from one project. JP Caparas wrote both [E08](#e08) and [E17](#e17) for Sulat. We count their shared findings once.

We checked Osmani's posts from December 27 and 28 ([E06](#e06) and [E07](#e07)) through [E09](#e09) and [E14](#e14). Both outlets cover the same two statements.

For [E18](#e18), we compared the full English text reproduced by [Impress Watch](https://www.watch.impress.co.jp/docs/news/2168731.html) with a [public copy of the post](https://www.nitter.cf/addyosmani/status/2137782466043654191). Both reproduce the same statement.

We also checked a public copy of our own post. For those December posts we could not read the X originals directly, so we derived their times from the post IDs.

On January 1, 2027, we read the original [statement](#e20) and [follow-up](#e21) on X and checked their timestamps and the two linked articles. All four sources come from Anthropic. We could not independently verify the progress of deletion.

**Official confirmation.** [Anthropic](#e16) confirms it ran and ended the desktop test and identifies [seven categories of data](#desktop-data) it collected. The company says it is deleting the data, except where the law requires retention.

**Documented observation.** In [E02](#e02), a live submission contained 20 readable fields and additional material. The team found 136 fields in a separate offline run.

**Inference.** Equal lengths might suggest a link between the two reports if size varied with the data. The artificial-data control produced the same length. To identify the live fields, we would need evidence of the contents of that submission.

On December 28 and 29 we reviewed public sources. On December 30 we also [inspected three Windows x64 packages](#e19). We did not run the component, reproduce the capture, inspect other platforms' packages or verify Anthropic's internal records.

---

## 13. Updates and corrections

### December 28, 2026 — Initial review

We reviewed the published research, package checks and employee statements. At the time, our finding about `20.3155.2` was limited to the two packages identified in [E13](#e13).

### December 28, 2026 — Clarification of our earlier coverage

In an [earlier satirical post](https://x.com/Banthropic/status/2137228106595549318), we mentioned a mobile carrier, a SIM country code and battery level alongside the desktop counter. We should have made the change of platform clear.

Those mobile examples appear in a [separate code review of Claude for Android](#e15). The five-second counter comes from the [desktop analysis](#e03), and the events counted differ by build. The Android findings tell us nothing about which fields Claude Desktop sent.

### December 29, 2026 — Company response and package checks

We added [Anthropic's account](#e16) of the test and its deletion plans. December 29 is our review date. We could not establish when the article first appeared. The company's disclosure about a similar mobile test does not establish that it collected the specific Android fields mentioned above.

We added [Sulat's results](#e08) for `20.3155.2`, including Linux, and separated the desktop release channels. We also clarified [E11](#e11). The researchers found a control for usage statistics and no separate switch for the device check. Our finding about user controls is unchanged.

### December 29, 2026 — File identification and research dates

Our earlier wording could have implied that the app created `umber-finch.bin` when it requested permission. We added [Sulat's follow-up](#e17), which documents the file in the Linux installer for `20.3155.1`. We still cannot identify the file described in [Anthropic's FAQ](#e16). We also clarified why a file search today cannot establish whether a check ran, especially [after an update](#e08).

We previously labeled December 24 as the date of the earliest research cited. It is the date of [LiteLoaderCC's macOS review](#e03). The author of the [Android study](#e15) tested Claude in an emulator on October 6. [Anthropic's FAQ](#e16) gives no dates for the company's mobile test.

Neither correction changes our assessment of the Windows capture. We still cannot verify what the encrypted block contained.

### December 29, 2026 — Employee response

We added [Osmani's apology](#e18) and his account of Anthropic's efforts to strengthen reviews before release. We checked the wording by comparing two public copies of the same post. Our assessment of what Claude Desktop sent remains unchanged.

### December 29, 2026 — Desktop data collection

We expanded our summary of [E16](#e16) to show the [seven categories](#desktop-data) Anthropic lists for the desktop test. We clarified the hashing exception for an app-generated public key and corrected wording that could have implied the check collected a history of remote access.

Anthropic's statement about the limits of collection comes from its FAQ answer about whether the check could control a computer. We still cannot identify the fields in the encrypted block of the [recorded Windows submission](#e02).

### December 30, 2026 — The remaining web reference

We added a [comparison of three Windows builds](#e19) to explain why `device_check_token` still appeared in the web code in `20.3155.2`. Our assessment of the [recorded Windows submission](#e02) is unchanged.

### January 1, 2027 — Anthropic’s apology and audits

We added [Patil’s statement](#e20) and [Anthropic’s follow-up](#e21). We separated the [Sift disclosure](#e22) from the findings on the desktop test. The [release guidance](#e16) and our assessment of the Windows capture are unchanged.

---

*Last reviewed January 1, 2027.*

*This case remains open for further evidence, company responses, and corrections.*

[Receipts by Banthropic](../../README.md) · [Banthropic on X](https://x.com/Banthropic)
