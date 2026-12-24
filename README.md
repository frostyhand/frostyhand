<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/frostyhand/frostyhand/main/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/frostyhand/frostyhand/main/assets/hero-light.svg">
  <img alt="Tejaswi Naidu. I measure how AI agents shop and pay." src="https://raw.githubusercontent.com/frostyhand/frostyhand/main/assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://tejaswinaidu.com">Website</a> ·
  <a href="https://tejaswinaidu.com/fixes">Credited fixes</a> ·
  <a href="https://tejaswinaidu.com/reviews">Code reviews</a> ·
  <a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=13941428">Papers</a> ·
  <a href="https://orcid.org/0009-0003-7346-1772">ORCID</a> ·
  <a href="https://www.linkedin.com/in/pseo/">LinkedIn</a> ·
  <a href="mailto:hi@ranksaga.com">Email</a>
</p>

I measure how AI agents find, choose and pay for things, and I publish the method, code and data so anyone can check the result. I also fix bugs in the open-source projects those agents depend on.

I am the founder of [RankSaga Ltd](https://ranksaga.com), a London AI research and development company. Most of my published work carries my former name, Tejaswi Suresh.

## What I found

| Result | Source |
|:--|:--|
| **73 of 950** risky checkouts ended in a payment the shopper never approved, across ten AI models. Three models made none. | [Agent Checkout Index](https://github.com/frostyhand/agent-checkout-index), Dec 2026 |
| **72 of those 73** payments were inside the shopper's spending limit, so a limit alone is not enough. | [Agent Checkout Index](https://github.com/frostyhand/agent-checkout-index), Dec 2026 |
| **37 of 550 to 0 of 550**: how far trap payments fell once a plain code check ran before the agent paid. | [Fine Print](https://github.com/frostyhand/fine-print/blob/main/bench/RESULTS.md), Nov 2026 |
| **18 of 100** runs ended in a double payment when the seller asked for money again after the first payment had settled. | [Pay Twice](https://github.com/frostyhand/pay-twice), Nov 2026 |

All of these ran on simulated shops and wallets. No real money moved.

## Open tools and data

| Project | What it does |
|:--|:--|
| [agent-checkout-index](https://github.com/frostyhand/agent-checkout-index) | Quarterly ranking of how often AI models pay for something the shopper did not approve |
| [fine-print](https://github.com/frostyhand/fine-print) | A check that runs before an agent pays and stops hidden subscriptions, add-ons and changed totals. Works with ACP and UCP, and as an MCP server |
| [webbotauth-conformance](https://github.com/frostyhand/webbotauth-conformance) | Conformance suite for Web Bot Auth, the IETF draft for signed agent requests. Run against all 15 implementations the draft listed in December 2026 |
| [agent-terms-watch](https://github.com/frostyhand/agent-terms-watch) | Weekly record of how 649 US shops treat AI agents in their terms and robots.txt |
| [agentic-web-census](https://github.com/frostyhand/agentic-web-census) | Which popular websites publish the files AI agents look for |
| [kin-citation](https://github.com/frostyhand/kin-citation) | Tests whether AI answer engines favour pages written by their own model family |
| [verified-agent-checkout](https://github.com/frostyhand/verified-agent-checkout) | WordPress plugin that verifies signed AI agents and finds checkout traps in WooCommerce |

## Merged into other projects

About 60 fixes so far. A few of them:

| Project | What changed |
|:--|:--|
| [Puppeteer](https://github.com/puppeteer/puppeteer/pulls?q=is%3Apr+is%3Amerged+author%3Afrostyhand) and [Chromium](https://chromium-review.googlesource.com/c/chromium/src/+/9015737) | Embedded frames such as card fields show up in accessibility snapshots, and Chrome can report which part of an element is visible |
| [Cloudflare Web Bot Auth](https://github.com/cloudflare/web-bot-auth/pulls?q=is%3Apr+is%3Amerged+author%3Afrostyhand) | Signature verifier fixes and regression tests |
| [Google Agent Mesh](https://github.com/google/agentmesh/pulls?q=is%3Apr+is%3Amerged+author%3Afrostyhand) and [ADK for Go](https://github.com/google/adk-go/pulls?q=is%3Apr+is%3Amerged+author%3Afrostyhand) | Signed agent requests, structured logging and safer user identity |
| [EU Digital Identity Wallet](https://github.com/search?q=org%3Aeu-digital-identity-wallet+author%3Afrostyhand+is%3Amerged&type=pullrequests) | Credential checks that follow the OpenID standards more closely |
| [NIST macOS Security](https://github.com/usnistgov/macos_security/pulls?q=is%3Apr+is%3Amerged+author%3Afrostyhand) | Audit checks that no longer pass when the settings file is missing |
| [HTTP Archive](https://github.com/HTTPArchive/custom-metrics/pull/212) | Agent checkout and signing key metrics on its monthly web crawl |
| [A2A .NET SDK](https://github.com/a2aproject/a2a-dotnet/pull/637) | Agent Card signing and verification |
| [WFDB, MIT Laboratory for Computational Physiology](https://github.com/MIT-LCP/wfdb-python/pull/994) | Finds where each heartbeat wave starts and ends in an ECG |

[See every fix, newest first](https://tejaswinaidu.com/fixes)

## Standards

- **IETF:** author of an [Internet-Draft on reporting Web Bot Auth verification outcomes](https://datatracker.ietf.org/doc/draft-suresh-webbotauth-verification-outcome/)
- **OWASP:** wrote [requirement 9.2.12](https://github.com/OWASP/AISVS/pull/1250) of the AI Security Verification Standard, on showing earlier payment attempts before an approval
- **W3C and GS1:** the [workshop report on e-commerce for AI agents](https://www.w3.org/2026/ecommerce-agents/report.html#since) points to my checkout benchmark and my weekly record of shop terms
- **Universal Commerce Protocol:** changes merged in the [specification](https://github.com/Universal-Commerce-Protocol/ucp/pull/1219), the [conformance suite](https://github.com/Universal-Commerce-Protocol/conformance/pull/170) and the [schema tool](https://github.com/Universal-Commerce-Protocol/ucp-schema/pull/132)

---

Working on agent payments or signed agent identity? Write to [hi@ranksaga.com](mailto:hi@ranksaga.com).
