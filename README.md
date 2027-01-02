# Media, Tech & AI Career Coach

*Your career strategy partner*

Bring the perspective of an executive coach and seasoned recruiter to every stage of your career.

Evaluate opportunities from both sides. Understand how hiring teams may assess you while determining whether the role, company, leadership and culture align with what you want next.

**[Open Career Coach in ChatGPT](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d)** · Free to use. Sign in to install it, or select **Try in chat** if you already have it.

**[Open Career Coach in Claude](https://claude.ai/customize/plugins/id/591d98d3-590c-426b-bc83-e635aa662d50%40anthropic-plugin-directory?via=directory)** · Free for personal use. Sign in to add the plugin. See the [Claude installation guide](claude-installation.md) for help.

## Start here

| Resource | What you can do |
| --- | --- |
| **[Career Coaching Toolkit](RECRUITER-GUIDE.md)** | Use eight practical prompts in a regular ChatGPT conversation. No installation needed. |
| **[Sample Prompts](sample-prompts.md)** | Find a question to ask about a job posting, a résumé bullet or an upcoming interview. |
| **[Use Cases](use-cases.md)** | Explore ten situations, from planning a career move to negotiating an offer. |
| **[Example Outputs](example-outputs.md)** | Read fictional examples from earlier tests of résumé edits, offer comparisons and interview answers. |

Feel free to adapt these prompts for your own job search or share a link with a friend. [See the reuse guide](INTELLECTUAL-PROPERTY.md).

<a id="fictional-examples"></a>

## Try it with one line from your résumé

> My résumé says “Helped launch a new ad format.” What might I be taking for granted? Ask me one question at a time.

<details>
<summary><strong>See how two follow-up questions change the bullet</strong> · Fictional example</summary>

**Coach** · What part of the launch did people come to you for?

**You** · Sellers were struggling to explain how clients would measure results. I built a demo around that question and trained 12 sellers to use it.

**Coach** · How do you know whether the sellers used the demo?

**You** · I checked the team’s meeting notes. Eight of the 12 used the demo in client meetings in the first month.

**Revised bullet**

> Built a demo showing advertisers how to measure results for a new ad format and trained 12 sellers. Eight used it in client meetings within the first month.

The bullet shows what you built and how quickly sellers used it. A claim about increased sales would need separate evidence.

</details>

Have a question you’d like to see here? [Suggest a prompt or share feedback](SUPPORT.md).

## Who it is for

Career Coach supports individual contributors, managers, directors and executives in media, tech and AI. Explore roles in sales, partnerships, marketing, product, design, engineering or finance, including moves between fields.

Receive candid, constructive feedback grounded in your actual experience, including where your qualifications may fall short and how to address those gaps.

## Capabilities

- **[Decide whether to apply](RECRUITER-GUIDE.md#assess-role-fit)** · Compare your experience with the job requirements and identify questions for the recruiter.
- **[Strengthen your résumé and LinkedIn profile](use-cases.md#2-resume-and-linkedin-review)** · Show what you did, what changed and where the team contributed.
- **[Practice an interview](RECRUITER-GUIDE.md#practice-an-interview)** · Rehearse one question at a time. Choose feedback after each answer or at the end.
- **[Plan your search](sample-prompts.md#search-strategy)** · Prioritize roles, [draft a recruiter follow-up](sample-prompts.md#recruiter-outreach) or work through a stalled hiring process.
- **[Prepare for an AI sales role](sample-prompts.md#ai-commercial-roles)** · Explain how you’d evaluate a customer’s workflow, the business case and the risks of a rollout.
- **[Compare offers](RECRUITER-GUIDE.md#compare-offers)** · Separate guaranteed pay from commissions and equity, and weigh the manager, team and scope.
- **[Plan your first 90 days](RECRUITER-GUIDE.md#plan-my-first-90-days)** · Decide whom to meet, what to learn and how to measure progress.

## Coaching and recruiting methodology

Suppose you trained six sellers and want your first management role.

**The recruiter’s question** · “Does this role require experience managing direct reports?” Check the posting and ask whether the hiring team will consider a first-time manager who has mentored others.

**The coach’s question** · “What changed for someone you trained?” Pick one seller, describe the feedback you gave and explain what they did differently. That gives you a concrete leadership story for the interview.

[Design principles](design-principles.md) · [Knowledge architecture](knowledge-architecture.md) · [More projects by Greg Lichtenthal](https://glichtenthal.github.io/agent-skills/)

## Verified testing results

Version 0.74.9 carries forward the coaching skill tested in 0.74.8. The results below describe those earlier tests.

In Codex, **0.74.8 and 0.74.7** each answered 398 fictional scenarios, including 84 multi-turn conversations. The same model generated the answers and graded them twice with version labels hidden. Both versions scored “usable” or better on both passes in **396 of 398 scenarios**. The results do not establish that either version is better.

In a separate ChatGPT check, the tester explicitly selected the skill for 10 fictional conversations. All six focused offer comparisons distinguished the pay components correctly. These checks did not measure automatic activation or hiring outcomes.

The Claude port has identical coaching instructions. In a private Claude check reported on January 1, 2027, all eight functional outputs passed with explicit skill selection. Independent execution tracing was unavailable. The Claude directory submission updated the README and manifest metadata. The coaching file, icon and license stayed unchanged. These checks do not establish cross-model output equivalence.

**[Testing methods, results and limitations](testing.md)** · [Historical per-run metrics](testing/gpt61-comparison-results.csv) · [Original GPT validation](release/v1.0/release-validation.md)

## Limitations and privacy

- Share only information you have permission to use. Remove names, contact details and confidential information from examples. Check your host product's privacy and memory settings before sharing sensitive material.
- Verify facts, calculations, job openings and company claims. Research depends on the tools available in your chat. The host product controls model choice, browsing, memory and integrations.
- Career Coach is an independent project by Greg Lichtenthal. It provides coaching and has no access to insider hiring criteria. It cannot place candidates or guarantee interviews, pay or offers. Seek qualified advice for legal, tax, immigration or financial decisions.
- You decide what to send, submit, publish or accept. Review every draft first.

This documentation repository excludes private career materials and proprietary instruction text. The separate [Claude release repository](https://github.com/glichtenthal/media-tech-ai-career-coach-claude) contains the approved 0.74.9 coaching skill under its proprietary personal-use license. Unreleased versions, development records and raw evaluation evidence remain private.

[Feedback & Help](SUPPORT.md) · [Privacy Policy](PRIVACY.md) · [Terms of Use](TERMS.md) · [Data and repository boundaries](limitations-and-privacy.md)

## Product history and availability

**[Media, Tech & AI Career Coach](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d)** is available on ChatGPT as **0.74.9**. This update links the listing to the public project and its eight-prompt Toolkit. Coaching behavior is unchanged from 0.74.8.

The original public custom GPT launched as **Media, Tech & AI Executive Recruiter**. Its [July 2026 release record](release/v1.0/README.md) and [screenshots](assets/screenshots/README.md) document that earlier product. Access to the [original GPT](https://chatgpt.com/g/g-69c612c858188191a9d6d98fddd5b5b6-media-tech-ai-executive-recruiter) today is unverified. Former users can install the plugin separately or use the [free Toolkit](RECRUITER-GUIDE.md).

The [Claude edition](claude-installation.md) carries the same 0.74.9 coaching skill in a Claude-specific package. The GPT, ChatGPT plugin, Claude package and separate API implementation each have their own version history.

**[Release notes](changelog.md)** · [Profile summary](PROFILE_README_SNIPPET.md) · [Earlier fictional examples](https://github.com/glichtenthal/media-tech-ai-executive-recruiter-gpt/blob/e5e12ebbc7428b97c46ba8fe9a31a7f019e9df6d/README.md#fictional-examples)

---

© 2026 Gregory Lichtenthal · [Personal-use license](LICENSE.md) · [Permissions and reuse](INTELLECTUAL-PROPERTY.md)
