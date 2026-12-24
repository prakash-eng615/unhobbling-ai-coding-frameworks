# Submitted requests with local paths replaced

These are the prompts I submitted for each audit. Only local filesystem paths have been replaced with placeholders for privacy and portability.

Each link opens plain UTF-8 text. These are path-redacted copies. There are no added headings, instructions or wrappers inside the files. The [new template](template.md) is separate.

| Run | Path-redacted file | Replacements | Final line feed |
| --- | --- | ---: | --- |
| 1 | [Superpowers for Opus](runs/01-superpowers-opus-path-redacted.txt) | 3 | No |
| 2 | [EGM for Opus](runs/02-egm-opus-path-redacted.txt) | 3 | No |
| 3 | [Superpowers for 6.2 without OpenAI material](runs/03-superpowers-62-path-redacted.txt) | 3 | No |
| 4 | [Superpowers for 6.2 with guidance](runs/04-superpowers-62-guided-path-redacted.txt) | 6 | No |
| 5 | [Superpowers for 6.3 with guidance](runs/05-superpowers-63-guided-path-redacted.txt) | 6 | Yes |

## Bind a working copy

Use the [pinned inputs](../sources.md) and [setup](../method.md). Replace each complete double-braced token once with an absolute path visible inside your isolated environment. Keep adjacent commas, semicolons and periods outside the path. Avoid a trailing directory separator.

| Token | What to supply |
| --- | --- |
| `{{SKILL_FILE}}` | The parent `SKILL.md` inside the pinned Claude API skill directory |
| `{{SKILL_DIR}}` | That same `skills/claude-api` directory, with its supporting files intact |
| `{{TARGET}}` | The root of the read-only framework checkout, also the working directory |
| `{{MODEL_GUIDE}}` | Only in runs 4 and 5. The raw Markdown guide for 6.2 and 6.3 respectively |
| `{{ASTRA_ARTICLE}}` | Only in runs 4 and 5. The same earlier GPT-6 Astra article in both |
| `{{REFERENCE_MANIFEST}}` | Only in runs 4 and 5. Your local provenance record for the two documents, described in the method |

## What was preserved

Runs 1–4 use the recorded submission. All four lack the final newline in the prepared text. Run 3 also retains six curly apostrophes where the prepared version used straight ones. Run 5 uses the submitted text inside the client’s paste wrapper, including the final newline. The wrapper was outside the user payload.

Before substitution, all five payloads matched their recorded checksums. Reversing only the 21 path substitutions locally restored all five inputs byte for byte. The [package checksums](../SHA256SUMS) cover the files you can read here, before you bind your own paths.
