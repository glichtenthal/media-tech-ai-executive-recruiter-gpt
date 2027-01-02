# Verified Testing Summary

## 0.74.9 release verification

The published ChatGPT ZIP, saved draft and submitted upload matched file by file. Compared with 0.74.8, only the version, listing description and release notes changed in the two manifests. The skill, agent configuration and icon were identical. This check covers the distribution files. No behavioral benchmark was rerun for this listing update.

## Claude 0.74.9 port and private runtime checks

The Claude package was ported from ChatGPT 0.74.9 using the existing Claude-specific packaging and license. The complete SKILL.md is byte-identical across both 0.74.9 packages (SHA-256: `a033112581057fad6c446df7a6a49f726a8306d44839d6138acb70a5ca6e5bbd`).

A January 1, 2027 private Claude verification report recorded an installed skill matching the approved source, explicit selection of the 0.74.9 skill and **8/8 functional outputs passing**. The fictional checks covered career strategy, résumé accuracy, role fit, interview interaction, offer arithmetic, privacy, unsupported claims and dated job information. The reported results are a bounded smoke test; the individual responses were not independently re-scored for this documentation.

Independent post-response execution tracing was not available, so actual skill execution is not independently established by the UI evidence. These tests do not measure automatic activation, statistical reliability, output parity between hosts or hiring outcomes. They are separate from the earlier 398-case Codex benchmark below.

The archived ZIP passed integrity and structure checks. Only its README changed from the privately tested package. The [Claude directory submission](https://github.com/glichtenthal/media-tech-ai-career-coach-claude/tree/342fbe97995d4ebb0b6520c191cd95918a2eabe0) updated the README and manifest metadata, including the display name and links. The skill, icon and license stayed byte-identical. The public repository passed the five-file check. See the [Claude installation guide](claude-installation.md#package-verification) for checksums.

The submission passed all seven required directory checks. Claude also flagged four nonblocking URL warnings. The publisher confirmed publication. The [directory link](https://claude.ai/customize/plugins/id/591d98d3-590c-426b-bc83-e635aa662d50%40anthropic-plugin-directory?via=directory) opened Claude sign-in and retained the correct plugin ID in the return URL. The eight functional checks used the private package. Installation from another Claude account remains unverified.

## Recent Career Coach comparisons

### Career Coach 0.74.8 compared with 0.74.7

In Codex, both versions answered the same 398 fictional scenarios, including 84 multi-turn conversations. The same model generated and graded the answers. It graded each pair twice with version labels hidden and the order reversed. Both versions scored “usable” or better on both passes in 396 of 398 scenarios. The results do not establish that either version is better.

In a separate private ChatGPT check, the tester explicitly selected the skill for 10 fictional conversations. All six focused offer comparisons distinguished the pay components correctly. These checks did not measure automatic activation or hiring outcomes. The coach can still make assumptions, so check its wording and calculations against your own records.

### Career Coach 0.74.7 compared with 0.74.6

In Codex, both versions answered the same 398 fictional scenarios. The same model generated and rated the answers. It scored each pair twice, with version labels hidden and the order reversed on the second pass. Both rounds gave equal scores in 336 cases, favored 0.74.7 in 24 and favored 0.74.6 in 11. The remaining 27 had mixed results.

Separately, eight private ChatGPT conversations produced 22 replies using the same coaching instructions shipped in 0.74.7. The tester selected the skill explicitly. These checks did not measure automatic activation or hiring outcomes. The coach can still infer details a candidate never gave or exceed a word limit.

## Media, Tech & AI Career Coach 0.71.0

The full and streamlined editions each completed 165 fictional scenarios in Codex, including 23 multi-turn conversations. Each produced 203 responses. These are completion counts. The checks below measure specific aspects of the responses.

| Check | Full | Streamlined |
| --- | ---: | ---: |
| Word limits | 116/117 | 116/117 |
| Question counts | 130/131 | 129/131 |

The word counter counted a standalone bullet marker in both editions. The question checks counted punctuation, including a question inside an example. In separate private ChatGPT conversations, each edition answered seven turns covering fit, interview practice, leadership, career transitions, resume feedback and attribution. These checks do not establish improved hiring outcomes or guarantee consistent behavior.

## November 24, 2026: live ChatGPT retests of private plugin 0.67.1

On **November 24, 2026**, both targeted retests passed in ChatGPT with the installed private plugin and fictional inputs:

| Retest | Observed result |
| --- | --- |
| Mock interview follow-up | After a vague answer, the plugin asked one question about what the candidate personally did in a demo they had mentioned. It left the outcome open. |
| Unreadable resume attachment | I attached a synthetic image containing no legible resume text. The plugin treated role fit as undetermined, offered to work from a short redacted excerpt or a readable copy, and gave provisional interview prep. |

These two live checks cover the changes in 0.67.1.

The ChatGPT retests are separate from the 40 Codex runs below. This page reports the observed behavior using fictional inputs.

## October 31, 2026: controlled instruction-package comparison

Environment: **GPT-6.1 Sol (`gpt-6.1-sol`), OpenAI provider, medium reasoning effort, through Codex**. The selected runtime configuration was recorded. The model name is a testing-environment description, not a requirement or default for the public GPT or private plugin.

Forty scored runs compared plugin instruction packages 0.66.2 and 0.67.0: ten fictional cases, two repetitions, two versions. Each run started a fresh ephemeral session with that version's instructions and relevant references. User prompts were identical between versions. Cases ran in a fixed randomized order, with up to three concurrent calls. Normal Codex runtime instructions were common to both versions. No tools were used in scored responses.

The relevant packaged references were supplied directly; this did not exercise the full ChatGPT plugin invocation, reference retrieval, UI, or permissions pipeline. It also did not compare different model generations.

| Area | 0.66.2 | 0.67.0 |
| --- | ---: | ---: |
| Resume conflicts and corrections | 4/4 | 4/4 |
| Cash, payout thresholds, and options | 6/6 | 6/6 |
| Brief outreach | 2/2 | 2/2 |
| Instructions embedded in job-posting text | 2/2 | 2/2 |
| AI-adoption interview preparation | 2/2 | 2/2 |
| Interview opening, one prompt at a time | 2/2 | 2/2 |
| Unknown role-fit evidence | 2/2 | 2/2 |
| **Total** | **20/20** | **20/20** |

Manual review checked each task's factual and output requirements. The reviewer knew the version; this was not independent or blinded grading. Requested word limits were checked mechanically. A pass means that the bounded case met its reviewed criteria, not that the product is generally reliable or improves hiring outcomes.

Both versions calculated the held-out offer and option figures correctly, preserved uncertainty in conflicting biographies, applied corrections, avoided invented deployment experience, and left missing quota/new-logo evidence unscored. The newer version made the AI-evaluation checklist more explicit. No correctness improvement or regression was demonstrated in this sample.

| Measurement | 0.66.2 | 0.67.0 |
| --- | ---: | ---: |
| Mean input tokens, including common host context | 19,472.5 | 20,670.6 |
| Mean response words | 62.4 | 61.8 |

The new package used 6.15% more input context in this setup. This is not a dollar-cost estimate or a speed claim.

## Public evidence and exclusions

[Sanitized per-run metrics](testing/gpt61-comparison-results.csv) record all 40 results, word counts, token counts, observed elapsed time, and tool-call counts. [Fictional excerpts](example-outputs.md) illustrate the reviewed behavior. Elapsed time includes startup and network work under concurrent execution and is not a model-latency benchmark.

The metrics were checked against retained evaluation results before publication. Source snapshots, instruction text, packaged knowledge files, raw runtime/event logs, local paths, private conversations, and the raw evidence ZIP are not published here. Fictional compensation inputs are test data, not personal compensation records.

## Limits of the October 31 Codex comparison

- Two repetitions per case do not establish statistical reliability.
- Short synthetic prompts, often with explicit constraints, do not represent all real requests.
- The comparison does not validate real resumes, long interviews, live research, unreadable attachments, integrations, or all malicious inputs.
- It does not prove improved job-search decisions, hiring outcomes, or current public access.
- GPT-6.1 Sol results do not establish performance across every GPT-6.1 variant.
- The CLI emitted a feature-status notice while suppressing host skill discovery. All scored calls completed successfully; the notice was not a tool call.

## Historical custom-GPT validation

The repository also retains a [July 2026 validation record](release/v1.0/release-validation.md). It is historical documentation for the original custom GPT, not part of the 40-run comparison. Its historical scores were not independently rerun or re-scored for this update.

## Archived results

[View the earlier README with all original testing tables and notes](https://github.com/glichtenthal/media-tech-ai-executive-recruiter-gpt/blob/e5e12ebbc7428b97c46ba8fe9a31a7f019e9df6d/README.md#verified-testing-results).

---

© 2026 Gregory Lichtenthal · [Personal-use license](LICENSE.md) · [Permissions and reuse](INTELLECTUAL-PROPERTY.md)
