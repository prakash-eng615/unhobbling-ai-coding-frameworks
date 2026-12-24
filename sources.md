# Inputs and provenance

Use the full commit IDs, even if a newer release has the same version label. Line numbers in the evidence refer to these revisions. Follow a commit link, choose **Browse files**, then use the path in the finding.

## Frameworks

| Framework | Revision used | Runs |
| --- | --- | --- |
| [Superpowers v7.0.2](https://github.com/obra/superpowers/commit/22f0b463e7a5e579904dd6211a520321035526f7) | `22f0b463e7a5e579904dd6211a520321035526f7` | 1, 3, 4, 5 |
| [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model/commit/68238d8db16af931b23c508c6d03bef6f8f16b07) | `68238d8db16af931b23c508c6d03bef6f8f16b07` | 2 |

EGM declared 0.2.0 but the checkout was 43 commits past the tag. In Superpowers, start with [receiving-code-review](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/receiving-code-review/SKILL.md), lines 43–56 and 173, for the Chapter 6 example.

## Anthropic method and supporting material

All five sessions used `anthropics/skills` commit `c82f95bc9d46711013adb11f692bcd915f559ce0`. Paths below start in `skills/claude-api`. Sizes and SHA-256 values cover the pinned file bytes. The first file alone supplied the published part of the system append.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| [shared/prompt-audit.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/prompt-audit.md) | 96188 | `d30a3bbafe2c0f249793b1606dc75ebbe2f18fec9636cbda0d458903a41bd298` |
| [SKILL.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/SKILL.md) | 114980 | `d5907e45353aa67e513b800cc7c68a7f869e254f3a3bbd94e295b459e4fd9118` |
| [shared/model-migration.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/model-migration.md) | 399220 | `2b0ed0341da1a497c56b6900d31d825b0620adbef94650957d6545e098ce39f7` |
| [shared/models.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/models.md) | 20526 | `7019d38731cf15242e2ec27f91dc5ac59126bc4998337836315dab923e544b7f` |
| [shared/prompt-caching.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/claude-api/shared/prompt-caching.md) | 34008 | `ffae709e30367b554b50f10d9004da51f5c2668d444a85ebea97ee2069b0ebbf` |

## OpenAI guidance

The first link in each entry opens the publisher’s reading page. The second identifies the Markdown response captured for the audit. Retrieval times are UTC, shown to the second. The hash covers the full response body, including front matter and examples, before any reformatting.

- **Run 4** used the [GPT-6.2 Astra guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) · [Markdown](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.2-astra.md). Retrieved 2026-12-17 14:29:19, 15,048 bytes. SHA-256 `d51a271ccee79b94428bc1d1a1591f9f98c424f2d9d084a37ccc4358dada40c0`.
- **Run 5** used the [GPT-6.3 Astra guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra) · [Markdown](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.md). Retrieved 2026-12-23 13:20:28, 7,296 bytes. SHA-256 `a48c75fc37493033c36fad902bbbaf249e618638607bf10e95785b25bd9df709`.
- **Runs 4 and 5** used [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) · [Markdown](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra.md). Published September 11, 2026. Retrieved 2026-12-17 14:28:20, 6,517 bytes. SHA-256 `a1deee4c0b3ca16a20385c27f0692e22d5150fdec81710c04742dd5da29f0468`. Run 5 reused those exact bytes. This article concerns an earlier generation. Use the relevant model guide for version-specific claims.

## What can still change

The OpenAI pages and Markdown endpoints are mutable. A matching title or working URL cannot establish byte identity. Save the response unchanged and compare its byte count and hash. If it differs, record a new input and describe the run as a variant. The old snapshots may no longer be available from the publisher.

The December 23, 2026 link check covered both framework commits, the Superpowers skill, the five Anthropic inputs, the six OpenAI URLs and the [credit and notice links](ATTRIBUTION.md). GitHub confirmed the [EGM license](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/LICENSE) at the audited commit as Apache License 2.0, blob `d645695673349e3947e8e5ae42332d0ac3164cd7`. A working link alone does not verify historical bytes.

[Method](method.md) · [Run index](prompts/substitutions.md) · [Overview](README.md)
