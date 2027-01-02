# Career Coach for Claude

## Availability

The Claude edition of Media, Tech & AI Career Coach is prepared at **0.74.9**. Public distribution is planned but has not started. These instructions apply to recipients of the authorized distribution ZIP. The public GitHub repository does not host the proprietary coaching instructions or the ZIP.

The Claude release is free for personal career use under the license included in the package. Claude account access, model usage and any host fees are separate.

## Install or update

1. Obtain the authorized `media-tech-ai-career-coach-claude-0.74.9-distribution.zip` from the publisher. Leave the ZIP intact.
2. In Claude, open **Customize → Plugins**. Choose the option to add or upload a custom plugin and select the ZIP.
3. Confirm the plugin is named `media-tech-ai-career-coach`, version `0.74.9`, and enable it if necessary. If replacing an older version, keep a backup and avoid running two versions concurrently.
4. Open a new chat, choose **Try in chat** where available or explicitly select the `career-coach` skill. Start with a fictional or redacted example.
5. If your account does not expose plugin upload, check the [Claude Help Center](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) and any workspace administrator restrictions. The public [Toolkit](RECRUITER-GUIDE.md) can also be used without this plugin.

The tested workflow used a personal Claude account. Interface wording may vary. The ChatGPT edition remains available separately through its [plugin listing](https://chatgpt.com/plugins/plugins_6b052aad7ab481919a10064717a1505d).

## Try it

- “My résumé says I helped launch a new product. Ask me one question at a time to uncover what I personally contributed.”
- “Here is a role description and my redacted background. Where is my fit strong, and what evidence is missing?”
- “Interview me for an enterprise AI sales role, one question at a time.”

The skill adds instructions only: it includes no connectors, hooks, scripts or publisher-operated service. Review your host account's privacy and memory settings and use only information you are authorized to share. Claude's own terms and privacy policies apply to its handling of your prompts and files; see [Anthropic's legal center](https://www.anthropic.com/legal). The Claude package's included LICENSE governs the publisher's personal-use permission.

## Package verification

| Item | SHA-256 |
| --- | --- |
| Claude 0.74.9 distribution ZIP | `0a31a837467e49ccf7d762c2969220faff752db39bd67384a5f7b757d599cac2` |
| Shared 0.74.9 SKILL.md | `a033112581057fad6c446df7a6a49f726a8306d44839d6138acb70a5ca6e5bbd` |

The distribution ZIP differs from the privately tested Claude package only in its README. The coaching instructions are byte-identical to the published ChatGPT 0.74.9 package supplied by the publisher. The private Claude installation was explicitly selected and its installed skill matched the approved source, according to the January 1, 2027 verification report. All eight functional outputs passed; an independent execution trace was not available. The repackaged distribution ZIP was checked for integrity and content equivalence, not separately installed. See [testing scope and limitations](testing.md#claude-0749-port-and-private-runtime-checks).

## Feedback

[Feedback & Help](SUPPORT.md). Include the host and plugin version, a short redacted or fictional example, and what you expected to happen. Do not include private records.

[Project overview](README.md) · [Release notes](changelog.md)
