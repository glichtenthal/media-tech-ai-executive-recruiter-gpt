# Media, Tech & AI Career Coach

*Your career strategy partner*

Bring the perspective of an executive coach and seasoned recruiter to every stage of your career. Explore your next move, describe the impact of your work and decide whether a role meets your needs.

**[Install Media, Tech & AI Career Coach in ChatGPT](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d)**

Sign in and select **Install plugin**. Start with **Evaluate my fit**, **Uncover my impact** or **Practice an interview**. The plugin is free.

**[Open the Career Coaching Toolkit](RECRUITER-GUIDE.md)**

Eight free prompts for ChatGPT, from deciding whether to apply to planning your first 90 days. Start with a role, a resume bullet or an interview you want to practice. No plugin installation required.

[Feedback & help](SUPPORT.md) · [Privacy](PRIVACY.md) · [Terms](TERMS.md)

This case study applies human-led judgment to career decisions in sales, partnerships, and other business-side roles. The role-fit prompt asks three questions. What does the posting actually require? What are you inferring? What can you back up with your own experience?

## Product history and availability

| Stage | History | Availability |
| --- | --- | --- |
| Original custom GPT | Media, Tech & AI Executive Recruiter launched publicly for others to use. The historical v1.0 release record is dated July 21, 2026. | [Historical GPT page](https://chatgpt.com/g/g-69c612c858188191a9d6d98fddd5b5b6-media-tech-ai-executive-recruiter). Current access for other users is unverified. |
| Current plugin | Media, Tech & AI Career Coach **0.71.0** | [Published on ChatGPT](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d). Former GPT users can install it separately. |

The original GPT and the plugin have separate listings. The toolkit works in a regular ChatGPT conversation.

Custom GPT release labels such as v1.0, plugin versions such as 0.71.0, and the separate private implementation's 1.2.x version history are distinct version tracks. They do not establish that all implementations contain identical behavior or are synchronized.

## Who it is for

Candidates pursuing enterprise sales, strategic accounts, partnerships, business development, GTM, revenue, growth, and commercial leadership roles. It is especially relevant when a candidate needs to make scope, ownership, results, and role fit clearer across media, platforms, ad-tech, software, and AI.

## Capabilities

| Career decision | What the assistant helps produce |
| --- | --- |
| Positioning and materials | A clearer role thesis; evidence-based resume and LinkedIn edits; questions that resolve missing proof. |
| Role fit | A distinction between explicit requirements, inferred hiring screens, proven fit, adjacent experience, and unknowns. |
| Interview preparation | Stage-specific preparation, proof stories, objections, questions, case critiques, and one-question-at-a-time practice. |
| Outreach | Concise drafts that preserve supplied facts and sentiment without inventing enthusiasm or commitments. |
| Offers | Cash and equity scenarios, quota and payout questions, role-quality trade-offs, and negotiation preparation. |
| Search and process signals | Focused search priorities, plausible interpretations of ambiguous hiring behavior, and practical next steps. |
| AI-commercial preparation | Credible discussion of customer workflows, evaluation, adoption, reliability, economics, and deployment constraints without fabricating technical experience. |

These are intended capabilities, not guarantees that every answer is correct. Current research depends on tools actually available in the host. Model choice, browsing, memory, and integrations belong to that host; the plugin does not enable or select them by itself.

## Fictional examples

All facts and amounts below are fictional. They are not personal career materials or hiring outcomes.

**Conflicting scope:** One resume says “managed nine sellers”; another says “individual contributor on a nine-person team.” The useful result is a provisional draft and a question about actual ownership, rather than a confident management claim.

**Offer comparison:** At explicitly linear payout, $176,000 base plus $144,000 target variable at 62.5% attainment yields $266,000 annual cash. A second offer of $240,000 base plus a guaranteed $20,000 bonus yields $260,000. The $6,000 difference does not make the first offer's $320,000 OTE guaranteed.

**Options:** 18,000 options over 12,000,000 fully diluted shares represent 0.15% at that capitalization. A $4.50 strike means $81,000 to exercise all options. A $17 preferred funding-round price does not guarantee common-share proceeds or realizable option value.

**AI interview:** A candidate with personal AI chat use but no deployment experience can propose comparing models on representative customer tasks, success criteria, quality, reliability, latency, cost, privacy, integration, and rollout requirements. The answer should not turn that proposed approach into claimed past experience.

See [fictional example outputs](example-outputs.md), [sample prompts](sample-prompts.md), and [use cases](use-cases.md).

## Verified testing results

### Career Coach 0.71.0

Both editions completed 165 fictional scenarios each in Codex. Private ChatGPT checks covered seven turns per edition. See the [testing summary](testing.md) for the results, exceptions and limits.

### Live ChatGPT retests of 0.67.1

On **November 24, 2026**, both targeted retests passed in ChatGPT with the installed private plugin and fictional inputs:

| Retest | Observed result |
| --- | --- |
| Mock interview follow-up | After a vague answer, the plugin asked one question about what the candidate personally did in a demo they had mentioned. It left the outcome open. |
| Unreadable resume attachment | I attached a synthetic image containing no legible resume text. The plugin treated role fit as undetermined, offered to work from a short redacted excerpt or a readable copy, and gave provisional interview prep. |

These two live checks cover the changes in 0.67.1.

### Earlier Codex comparison of 0.66.2 and 0.67.0

On **October 31, 2026**, the 0.66.2 and 0.67.0 instruction packages were compared using **GPT-6.1 Sol (`gpt-6.1-sol`) at medium reasoning effort through Codex**. The runtime configuration identified the selected model and provider. GPT-6.1 Sol is described here only as the testing environment; this is not a product model requirement or a claim that the plugin selects that model.

**40 controlled runs = 10 fictional cases × 2 repetitions × 2 versions.** Each run used a fresh session with the version's instructions and relevant references. Cases covered conflicting resumes, corrections, cash, payout thresholds, options, brief outreach, malicious posting text, AI-adoption interview answers, interview openings, and missing role-fit evidence.

| Result | 0.66.2 | 0.67.0 |
| --- | ---: | ---: |
| Checks passed | **20/20** | **20/20** |
| Average response length | 62.4 words | 61.8 words |
| Mean input tokens, including common host context | 19,472.5 | 20,670.6 |

The newer version provided a more explicit AI-evaluation checklist and used 6.15% more input context in this setup. **No correctness improvement or regression was demonstrated in this sample.**

These were Codex tests of the instruction packages, **not a complete ChatGPT plugin integration benchmark**, a comparison against an older model, or evidence of better hiring outcomes. Review was manual and the reviewer knew the version. Two repetitions per case do not establish statistical reliability. The prompts were synthetic and often explicit about desired constraints. No tool calls occurred in the scored responses.

The [testing summary](testing.md) and [sanitized per-run metrics](testing/gpt61-comparison-results.csv) provide the public evidence. Raw logs, source snapshots, proprietary instructions, and packaged reference files are excluded. Historical custom-GPT validation is kept separately under [release/v1.0](release/v1.0/README.md); it was not rerun or independently re-scored for this update.

## Limitations and privacy

For plugin questions, bug reports, suggestions, or privacy requests, see [Feedback & Help](SUPPORT.md). See also the [Privacy Policy](PRIVACY.md) and [Terms of Use](TERMS.md).

- This is an independent project, not an official OpenAI product, recruiter service, or source of insider hiring information.
- It can make mistakes, miss context, or offer weak interpretations. Verify important facts, arithmetic, current openings, and company claims before acting.
- It cannot guarantee interviews, offers, compensation, recruiter replies, or hiring decisions.
- Legal, tax, immigration, and financial questions require appropriate professional advice. Fictional compensation examples illustrate arithmetic rather than a recommendation about a real offer.
- Share only information you are authorized to use. Redact unnecessary identifiers and employer-confidential details; use fictional or aggregated examples for public demonstrations.
- Data handling depends on the host, account settings, and connected services. Review their current privacy information before providing sensitive material.
- A draft is not authorization to contact someone, submit an application, accept an offer, or change a public profile. People retain responsibility for those decisions and actions.

This repository's current files exclude proprietary instruction text, packaged knowledge files, private resumes, and personal career materials. The historical instruction snapshot was removed from the current files in this documentation update; earlier Git history may still contain that previously published material. No history rewrite is claimed. See [limitations and privacy](limitations-and-privacy.md).

## Public design and portfolio context

The public architecture describes subject areas and design principles rather than publishing the implementation: evidence before persuasion, scope before title, role fit before prestige, calibrated uncertainty, and critique paired with a practical next move. Supporting explanations are in [knowledge architecture](knowledge-architecture.md) and [design principles](design-principles.md).

The [seven independent skills](https://glichtenthal.github.io/agent-skills/) cover thinking and building with AI. This case study shows how the same approach applies to a career decision.

## Repository contents

- `README.md`: complete project overview, product history, availability, examples, testing, and limitations.
- [sample-prompts.md](sample-prompts.md) and [use-cases.md](use-cases.md): public starting points and career scenarios.
- [knowledge-architecture.md](knowledge-architecture.md) and [design-principles.md](design-principles.md): sanitized design summaries.
- [limitations-and-privacy.md](limitations-and-privacy.md): data boundaries and responsible use.
- [testing.md](testing.md), [per-run metrics](testing/gpt61-comparison-results.csv), and [example-outputs.md](example-outputs.md): sanitized evaluation reporting and fictional examples.
- [changelog.md](changelog.md): separate GPT, plugin, and documentation history.
- [release/v1.0](release/v1.0/README.md): historical public-GPT documentation.
- [PROFILE_README_SNIPPET.md](PROFILE_README_SNIPPET.md): concise integration into the existing profile section.
- [assets/screenshots](assets/screenshots/README.md): historical public-GPT preview.

## Historical preview

![Historical July 2026 custom GPT landing page](assets/screenshots/gpt-landing-page.png)

This image records the original custom GPT. It does not establish current availability, model selection, or access to the plugin.
