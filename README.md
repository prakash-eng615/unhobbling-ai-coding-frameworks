# Unhobbling AI Coding Frameworks

Five prompt audits of Superpowers and EGM using Anthropic’s methodology.

## Which instructions in Superpowers and EGM are still earning their place?

A rule that once kept an agent on track can get in the way later. How would you tell the difference between a workaround for an older model and a safeguard worth keeping?

In five audits, **Claude Opus 5.5** read the instructions and proposed changes. In the last three, GPT-6.2 or GPT-6.3 Astra was the intended reader. Astra never ran. I haven't applied or tested the recommendations.

> These are the prompts I submitted for each audit. Only local filesystem paths have been replaced with placeholders for privacy and portability.

## Choose a starting point

- **Try an audit.** Start with the [method and isolation steps](method.md), then adapt the [new V1 template](prompts/template.md). The request alone leaves out the system instructions, permissions and reference files.
- **Inspect a run.** Each row links to the submitted user text with paths replaced. The [substitution index](prompts/substitutions.md) explains how to bind the paths. The [source register](sources.md) identifies the exact revisions and reference snapshots.
- **Follow Chapters 4 and 5.** Explore [all 33 original findings](evidence/original-two.md). Of 17 proposed changes, 14 made the model-aware shortlist. Nine examples carry the five themes.
- **Follow Chapter 6.** Compare [what the audits said about the same passages](evidence/astra-comparison.md). If one review comment is unclear, should work on an independent comment wait too?

## Five runs in December 2026

| Run and path-redacted request | Intended reader | OpenAI references supplied | Findings | Proposed changes | Flags |
| --- | --- | --- | ---: | ---: | ---: |
| [1 · Superpowers](prompts/runs/01-superpowers-opus-path-redacted.txt) · Dec 11 | Opus 5.5 | None | 19 | 9 | 10 |
| [2 · Elephant-Goldfish Model (EGM)](prompts/runs/02-egm-opus-path-redacted.txt) · Dec 11 | Opus 5.5 | None | 14 | 8 | 6 |
| [3 · Superpowers](prompts/runs/03-superpowers-62-path-redacted.txt) · Dec 16 | GPT-6.2 Astra | None | 29 | 11 | 18 |
| [4 · Superpowers](prompts/runs/04-superpowers-62-guided-path-redacted.txt) · Dec 17 | GPT-6.2 Astra | 6.2 guide and earlier article | 19 | 10 | 9 |
| [5 · Superpowers](prompts/runs/05-superpowers-63-guided-path-redacted.txt) · Dec 23 | GPT-6.3 Astra | 6.3 guide and earlier article | 21 | 9 | 12 |

A proposal is a finding with a suggested edit. A flag leaves a decision open. A higher count says nothing by itself about framework quality. See [limits and counterexamples](evidence/limitations.md) before drawing conclusions.

[Credits and rights](ATTRIBUTION.md) · [License for original material](LICENSE.md) · [File checksums](SHA256SUMS)
