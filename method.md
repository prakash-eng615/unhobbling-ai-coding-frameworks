# How the audits worked

The auditor read instructions as a reviewer would. It looked for stale rules, contradictions and assumptions about a particular model. It never tried the framework on a coding task.

**Two roles matter.** Claude Code 2.1.332 ran `claude-opus-5-5` at high effort in five separate sessions. The intended reader was Opus 5.5 at high effort for runs 1–2, GPT-6.2 Astra at high reasoning effort for runs 3–4 and GPT-6.3 Astra at high reasoning effort for run 5. A target label tells the auditor whose behavior to consider. It does not start that model.

## 1. Choose the input and preserve its history

Start with the [five requests](prompts/substitutions.md) or adapt the [new example](prompts/template.md). Write down the framework, the intended reader, the surfaces you want examined and the references the reviewer may consult.

Obtain the repositories from the publishers in the [source register](sources.md). Use a fresh full clone for each target, with history, outside your normal projects. Disable automatic hooks, filters and project integrations before checkout. Select the exact commit in detached mode. Confirm the full HEAD ID, a clean worktree, non-shallow history and accessible parent commits. An archive alone loses the evidence needed to date an instruction. Compare the raw file sizes and SHA-256 values for the method and references. Record your own pre-run file inventory and hashes.

Before exposing a checkout to tools, follow the pinned method’s repository safety checks. Inspect ownership, links, special files and configuration that could execute helpers or redirect reads. Use its guarded, read-only history operations only when the prerequisites pass. If a check is inconclusive, leave that history unverified. A failed temporary-directory setup can make a configuration check look empty.

## 2. Separate the subject from the instructions

Use an isolated environment. Make the target the working directory but protect the checkout and its history against writes. Keep Anthropic’s Claude API skill directory and any publisher references read-only in separate locations. Give the session fresh, empty scratch and output directories outside those trees. Keep credentials, unrelated work and personal instructions out of reach.

Treat project instructions, examples and agent briefs as evidence. Prevent automatic loading of target skills, project memory, startup hooks, plugins and project settings. Do not run target scripts, tests, examples, evals or tool integrations. Inspect permitted prompt assembly as text. Keep the audit guide’s file exclusions, including settings, hook configuration and MCP configuration. Do not run the separate harness audit.

The historical launch requested safe and restricted operation, empty inherited settings sources, explicit session settings, strict empty MCP configuration, disabled slash commands, hooks, bundled skills and automatic memory, and excluded project instruction loading. The selected tools were Read, Glob, Grep, Bash, Write, Edit, TaskOutput and TaskStop. The operating rules confined supplementary writes to scratch and output. Source edit denials, shell sandboxing, restricted reads, an empty network allowlist and no unsandboxed fallback supplied additional boundaries. No web retrieval or delegation was available to the auditor. Native client context still existed. No target code execution or source edits were observed.

## 3. Assemble the references before starting

Keep the parent skill and its support tree together. For runs 1–2 the Claude migration sections for Opus 5 and 5.5 mattered. The models and caching files were available to all five sessions. Run 3 had no supplied OpenAI material. For runs 4–5 obtain the matching Markdown guide and the earlier article from the [register](sources.md) outside the audit session.

For a guided run, make your own local JSON record with a `references` array. Give each entry a publisher, model generation, applicability note, source URL, Markdown URL, final URL, UTC retrieval time, local filename, byte count, SHA-256 and any transformation. Use unmodified Markdown for a historical comparison. Record mismatches explicitly. Keep examples in those documents inactive. Bind the [placeholders](prompts/substitutions.md) to the paths as the auditor will see them.

## 4. Supply the method separately from the request

Chapter 3 demonstrates the native `/claude-api prompt-audit` route. The experiments bypassed that dispatcher. The built-in copy differed from the pinned published file. Pasting a historical request by itself omits the method.

1. Read the complete pinned `shared/prompt-audit.md` as raw bytes. Use that unchanged file as the first part of a system append. Keep the client’s own system context separate. The parent `SKILL.md` was available for consultation.
2. After a clear separator, supply a distinct operational addendum. In your own words, identify the two writable directories, allow only supplementary notes there, prohibit source changes, require the report and proposed diff in the final answer, disable delegation and web retrieval, require pinned references and disclosure of gaps, and forbid unsandboxed retries. This boundary was local to the experiment.
3. Use the historical client’s `--append-system-prompt-file` facility or document your equivalent. Check that the full guide through Step 7 and the addendum fit and were supplied. Confirm the active model, effort, tools, working directory, restrictions and manual permission mode before sending the bound request as a separate user message. If equivalent isolation is unavailable, stop before exposing the target.
4. Start fresh for each run. Runs 1–4 used remote submissions. Run 5 used a direct Mac paste with the remote-control launcher. Keep the actual submitted text separate from any prepared draft. Record permission changes and the files actually returned by tools.

## 5. Inspect the output

Trace scope and model exceptions first. Inventory descriptions, skills, templates, callers and supporting references. Separate shipped runtime text, contributor instructions and adaptations for other hosts. Check relevant history and caller relationships. Ask what concrete failure each constraint prevents. Protect approval gates and deliberate controls when the evidence is ambiguous.

Follow the published sequence from scope and inventory through provenance, classification, pattern checks and the keep list. Check for dated wording, inconsistent skill rules, misleading tool descriptions and applicable request settings. Expect a numbered report, separate proposed edits if any, and Step 7 verification recommendations. Allow zero findings. Keep the original answer private and compare its sections to the extraction. Verify cited lines and history, search for consumers and compare before/after target hashes. Do not apply proposals as part of this review.

Count each finding once within its run. Record confidence and proposed action separately from coverage. A rewrite, addition or removal counts once even if it spans several files. A flag leaves the decision open. Cross-reference the same path, passage and underlying issue in other runs. Check supporting documents before attributing an edit to a model. Keep reviewer objections and editorial selection separate.

The actual runs diverged from the intended setup. [Permissions, read coverage and patch checks](evidence/limitations.md) explain why this procedure can repeat the approach but cannot recreate the sessions or predict their outputs. See the [original finding map](evidence/original-two.md) and [Astra comparison](evidence/astra-comparison.md).
