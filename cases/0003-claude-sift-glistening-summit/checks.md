# Case 0003 — How We Checked the Scans, Script and Packages

[Back to the case](README.md) · [E12 · Web](#web) · [E13 · Windows](#windows)

**Banthropic research · December 30, 2026 · UTC +0**

We retrieved the public files on December 30, 2026. The times below show when WhoGetsMyData ran its scans. The package dates do not tell us when an update reached a particular computer. We did not run Claude, execute the downloaded script or test an account.

<a name="web"></a>

## E12 · The sign-in page and Sift’s script

### 1. Do the two records match what the publisher signed?

We downloaded the public evidence bundles for WhoGetsMyData scans [21137](https://whogetsmydata.com/scan/21137) and [378013](https://whogetsmydata.com/scan/378013). Both tested `claude.ai/login`. For each, we computed the SHA-256 digest of `evidence.json` and checked the digest and scan ID against the signed message. Following the service’s [signature documentation](README.md#e11), we used OpenSSL to verify both Ed25519 signatures with its [published key](https://whogetsmydata.com/evidence/key), ID `e6fcdb666123e195`.

| Item | 21137 · [E10](README.md#e10) | 378013 · [E01](README.md#e01) |
|---|---|---|
| Scan time | 2026-09-28 20:39:16 | 2026-12-12 15:30:40 |
| Tool | WhoGetsMyData 5.19.2, scanner 1.4 | WhoGetsMyData 5.44.0, scanner 1.5 |
| Browser | Chromium 153.0.8010.12 | Chromium 158.0.8127.18 |
| Signature | Passed | Passed |

SHA-256 digests for `evidence.json`

- 21137 · `5eebe9af9053871d4a9bebd8ea29ad8af1b99a53bdca70eeb5e12ef276e9c5a7`
- 378013 · `26780a69570035b9836ec6ebf9c8576412d75ad2ede65fdda9c07c9a16e27b44`

Both records match what the service signed. A signature cannot tell us whether the scanner classified an action correctly. The same team conducted both tests.

### 2. What browser activity did the records show?

We compared the scripts and GIF URLs for `s-cdn.anthropic.com` with the cookie results for the page as a whole.

- **September.** The record lists `/s.js` and one GIF request before a choice. It shows no successful rejection and marks the result `unknown`. The version of that script remains unknown.
- **December.** The scanner marked the choice `Reject all cookies` as `respected`. It counted 0, 0 and 2 trackers across the page before a choice, after rejection and after acceptance. Each stage lists one GIF URL for that host. Each saved address is 400 characters long, too little to recover the full query.
- **Fingerprinting.** The December entry for `/js/s-122.js` under `tracking_techniques.fingerprinting` lists Canvas, audio and WebGL alongside all three stages. It does not give individual results for each technique at each stage. We cannot match a particular result to a particular GIF request.

### 3. Does the file we obtained match a published Sift release?

On December 30, we retrieved `s-122.js` from the [same Anthropic URL](https://s-cdn.anthropic.com/js/s-122.js). After HTTP decompression the file was 58,420 bytes. The Subresource Integrity (SRI) value we calculated matched [Sift’s published value for version 122](https://developers.sift.com/docs/curl/javascript-snippet).

`sha256-bClyCuF8tVAo5Tt+KAWu1vAtLUDo5XNbn88wfff5jZo=`

A direct connection to Sift’s own content delivery network failed during TLS negotiation. We relied on Sift’s published checksum. The December 12 record contains no copy of the script. Our comparison cannot establish whether every byte was the same that day or which desktop builds loaded it.

---

<a name="windows"></a>

## E13 · Three Windows x64 packages

### 1. Which files did we examine?

The links below download full Windows packages from Claude, about 283–291 MB each. We read the version inside each package and inspected the file list and two inner archives. We downloaded all three packages on December 30.

| Direct download by version | Bytes |
|---|---:|
| [20.3155.1](https://downloads.claude.ai/releases/win32/x64/AnthropicClaude-20.3155.1-full.nupkg) | 283,370,939 |
| [20.3155.2](https://downloads.claude.ai/releases/win32/x64/AnthropicClaude-20.3155.2-full.nupkg) | 282,959,956 |
| [20.10192.1](https://downloads.claude.ai/releases/win32/x64/AnthropicClaude-20.10192.1-full.nupkg) | 290,622,625 |

- For `20.3155.2` the SHA-256 digests of the package, `app.asar` and `ion-dist.asar` all matched [LiteLoaderCC’s fixed record](README.md#e14).
- For `20.10192.1` the filename, byte count and SHA-1 matched the [Windows update feed](https://downloads.claude.ai/releases/win32/x64/RELEASES) we retrieved on December 30. That feed changes. It listed SHA-1 `5BB94ED154B08B53F31ABE51CCAD3573A9B4CE51`.
- We did not separately verify publisher code signatures. The comparison cannot establish the rollout date for each channel.

### 2. What did we count?

We examined `app.asar` for the desktop app and `ion-dist.asar` for its bundled web pages. None of the outer ZIP directories listed a standalone `umber-finch.bin`. Inside `app.asar` in `20.3155.1` we found the 255,597-byte file.

Except where a row counts files or assignments, the figures count case-sensitive, literal matches in `.js`, `.mjs` and `.cjs` files. A match count tells us nothing about the number of requests.

| Item | 20.3155.1 | 20.3155.2 | 20.10192.1 |
|---|---:|---:|---:|
| Desktop · copies of `resources/umber-finch.bin` | 1 | 0 | 0 |
| Desktop · `device_check_token` | 1 | 0 | 0 |
| Web · `device_check_token` | 1 | 1 | 0 |
| Web · `cai_glistening_summit` | 8 | 8 | 0 |
| Web · files containing that name | 6 | 6 | 0 |
| Web · `SendBrowserReport` | 2 | 2 | 0 |
| Web · files containing all four names below | 1 | 1 | 0 |
| Web · assignments of `s-cdn.anthropic.com` to `siftCdnHost` | 1 | 1 | 1 |

In each build we looked for any one web script containing `cai_glistening_summit`, `SendBrowserReport`, `device_check_token` and `browser_report` together. Each of the first two builds had one. A direct comparison found all 5,332 bytes identical.

The script’s SHA-256 digest was `f90565e9773d051c34cdf72cdaefe1b6e9cb3028954c19c74a0aae617abc24f6`.

No file met all four conditions in the third build. A search for fixed names can miss renamed, dynamically generated or remotely loaded code. The packages cannot establish whether the check was active, whether a request went out or what a server received or deleted.

### 3. SHA-256 digests for the packages and archives

#### 20.3155.1

- Package · `cec37fc1a0f04aceb1aac0ca12b67e6a170f056ad1718b35850cea5b35736b12`
- `app.asar` · `85406a33c468e7bf06709cc4f2f058d6ac0e447b0d4d912aa2c94d9b274abd71`
- `ion-dist.asar` · `cc74b20d42e9ddb2e95aaa9f503b03ecae2824388c10fcfc847da0e26d40a1d5`

#### 20.3155.2

- Package · `4fbb8721cbdf2ee3e05b87f328a7b0d20fb38cb6cf547e14127f8648a5ac4965`
- `app.asar` · `3e17e6e6e17383b36331dfbb7bee29ac28909b12e7c70a70be85f55a39d1df12`
- `ion-dist.asar` · `89566774c8b0ef89cde2a8d37f8e95672ce6ef09e20ee206eac4c4ac82968024`

#### 20.10192.1

- Package · `575772716447582822b7705f81aef814eea9a8a32a7dae6570dcf4b9be3ff778`
- `app.asar` · `9e15719dd94e5e2a78fe5c158679242c091fb9d886b7c885228e0ba870309642`
- `ion-dist.asar` · `4d4aff3f6dc1ae1bc890190cc2cd580013dd81f51ba37672deac5164f8c7c1ff`

---

[Back to Case 0003](README.md) · [Windows findings](README.md#windows)
