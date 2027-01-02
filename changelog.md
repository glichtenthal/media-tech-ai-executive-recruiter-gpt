# Changelog

Version labels belong to distinct tracks: historical custom GPT releases, the ChatGPT and Claude plugins, and this public documentation. They do not imply synchronized implementations.

## Claude edition 0.74.9 (January 1–2, 2027)

- Set up a dedicated [public release source](https://github.com/glichtenthal/media-tech-ai-career-coach-claude) containing only approved 0.74.9 files, and a separate private development and evidence repository.
- Updated the Claude README and manifest for directory installation. The [submitted revision](https://github.com/glichtenthal/media-tech-ai-career-coach-claude/commit/342fbe97995d4ebb0b6520c191cd95918a2eabe0) preserves the skill, icon and license. All seven required checks passed. The publisher released [Claude 0.74.9](https://claude.ai/customize/plugins/id/591d98d3-590c-426b-bc83-e635aa662d50%40anthropic-plugin-directory?via=directory) in the directory after approval.
- Ported the complete ChatGPT 0.74.9 coaching skill into the Claude package without changing its instructions.
- Private Claude validation reported eight passing functional outputs, explicit skill selection and a matching installed skill. Independent execution tracing was unavailable.
- Prepared and archived the personal-use distribution ZIP with README-only changes from the privately tested package. Verified ZIP contents and coaching parity.
- Added [installation instructions](claude-installation.md) and [testing scope](testing.md#claude-0749-port-and-private-runtime-checks). The live ChatGPT release remains unchanged.

## What changed in 0.74.9

Published December 29, 2026. The About section now links to the [public project](README.md) and describes the [eight-prompt Toolkit](RECRUITER-GUIDE.md). The three conversation starters, coaching skill, agent configuration and icon are unchanged from 0.74.8.

The published ZIP, saved draft and original upload contained the same five files with matching contents. The two manifests changed only in version, listing description and release notes compared with 0.74.8. The [earlier behavioral results](testing.md) retain their original scope.

## Documentation and permissions

- Added a [personal-use license](LICENSE.md) and [reuse guide](INTELLECTUAL-PROPERTY.md) for the public materials.
- Removed the earlier GPT instruction text from the public branch histories and the v1.0 tag. The historical test results remain intact. Earlier downloads and references outside those branches may persist.

## What changed in 0.74.8

Released December 29, 2026. You can start with a rough resume bullet or a question about a role. The coach is designed to ask one question at a time and work from the experience you share in that conversation.

For example, if you say “I helped launch a new product,” the coach might ask which decision you made. That detail can help you describe your contribution, explain it in an interview and identify what a reference could confirm.

When comparing offers, the coach checks whether a pay difference comes from base salary, guaranteed bonuses or projected earnings. A one-time bonus can change which offer pays more in year one, even when the other role has a higher base salary.

## What changed in 0.74.7

Released December 26, 2026. This update helps you describe the work you personally did and decide whether your experience matches a job’s requirements.

For example, suppose you trained six sellers who reported to someone else. The coach can help you describe that leadership on your resume and check whether a role welcomes first-time managers or requires previous experience managing direct reports. It also pays closer attention to your stated career goals and requested answer length.

[Read the testing results for both releases](testing.md#recent-career-coach-comparisons).

## Media, Tech & AI Career Coach — December 16, 2026

- Updated the project name, guide and feedback pages. The original public GPT was called Media, Tech & AI Executive Recruiter.
- Published [Media, Tech & AI Career Coach](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d) 0.71.0 on ChatGPT. The full proprietary edition remains private. See the [testing results](testing.md).
- Expanded the [Career Coaching Toolkit](RECRUITER-GUIDE.md) to eight standalone prompts.

## Private plugin — 0.67.1 (November 24, 2026)

- Mock interviews now ground follow-up questions in the candidate’s answer. In ChatGPT, the plugin responded to a vague answer with one question about the candidate’s own contribution to a demo they mentioned.
- When a resume file is unavailable or unreadable, the plugin offers a short redacted excerpt or a readable copy as ways to continue. In ChatGPT, it handled a synthetic image with no legible text, left role fit undetermined, and still gave useful interview prep.
- Both targeted ChatGPT retests passed. See the [testing summary](testing.md#november-24-2026-live-chatgpt-retests-of-private-plugin-0671). Version 0.67.1 remains private.

## Documentation update — October 31, 2026

- Documented the original public GPT and then-private plugin separately, with dated availability observations.
- Added the verified GPT-6.1 Sol instruction-package comparison: 40 controlled Codex runs, 20/20 checks passed for each version, and explicit evaluation limits.
- Added sanitized per-run metrics and fictional examples; kept raw evidence archives and product implementation private.
- Removed the historical verbatim instruction file from the current public files and updated its references. Earlier Git history was not rewritten.
- Refined only the Career coaching entry in the profile's existing Applied Judgment Systems section.
- No product behavior, plugin release, sharing setting, or public submission changed.

## Private plugin — 0.67.0

- Added clearer handling of conflicting resume versions, corrections, offer calculations, and host capabilities.
- Added protections against instructions embedded in source material and preparation for evaluating changing AI models.
- Kept concise drafting and interactive interview behavior explicit.
- Compared against plugin 0.66.2 on October 31, 2026; see [testing](testing.md).

## Historical custom GPT — v1.0

The existing release record is dated July 21, 2026. It documents the public GPT's evidence-focused role-fit, materials, interview, offer, search, outreach, and process-signal workflows, plus historical validation. This is not plugin version 1.0 or proof of current public access.

See [historical release record](release/v1.0/README.md).

## Historical repository scaffolding — v0.2 and v0.1

- Added public positioning, use cases, sample prompts, design principles, knowledge architecture, privacy notes, profile integration, and the original GPT link.

---

© 2026 Gregory Lichtenthal · [Personal-use license](LICENSE.md) · [Permissions and reuse](INTELLECTUAL-PROPERTY.md)
