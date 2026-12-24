# How 33 findings became five themes

Both the auditor and the intended reader were Opus 5.5. The auditor reported 19 findings for [Superpowers](../prompts/runs/01-superpowers-opus-path-redacted.txt) and 14 for [EGM](../prompts/runs/02-egm-opus-path-redacted.txt). The video selection was a separate editorial decision.

| Run | Proposals | Flags | Model-aware proposals | Main | Supporting | Omitted as standalone |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 · SP | 9 | 10 | 6 | 4 | 1 | 1 |
| 2 · EGM | 8 | 6 | 8 | 5 | 1 | 2 |
| Total | 17 | 16 | 14 | 9 | 2 | 3 |

**What counted?** An actionable finding included an edit. A model-aware candidate raised a question about how a model might respond to the instruction, sometimes mixed with ordinary maintenance issues. The broader review considered 18 candidates, including four SP flags (10–13). Requiring an actual proposal left SP 4–9 and EGM 2–9. SP 1–3 were actionable outside this selection. Other flags range from deliberate controls to terminology and uncertain platform behavior. None of these labels demonstrates a behavioral effect.

## Five questions from the video

1. **Earlier models.** Does the old cost rationale still justify limiting progress updates? SP 4 has the clearest historical link to a previous model.
2. **Emphasis and repetition.** Does the reader need the same command several times? Compare EGM 2 and 3 with SP 9. EGM 6 shows why local rules may still be needed.
3. **Verification.** Which claim needs which check? SP 6 and EGM 7 distinguish concrete evidence from a blanket demand to check again.
4. **Delegation.** Does the extra reviewer or analyst justify the extra work? Compare SP 7 with EGM 8. SP 8 adds the case of a tiny task.
5. **Review filtering.** Should the reviewer find issues first and triage later? EGM 9 could change when a review can pass.

## Reading the map

SP always means run 1 and EGM always means run 2 on this page. The middle columns paraphrase the auditor. The last column records editorial use. Main and supporting rows name the theme number. Omitted rows remain in the 14. A dash means outside that shortlist. Paths are relative to the linked commits. Numbers after a filename are source lines. Each row gives a primary location and, where helpful, related passages.

### Run 1 · [Superpowers at 22f0b46](https://github.com/obra/superpowers/commit/22f0b463e7a5e579904dd6211a520321035526f7)

| ID | Pinned location | Action | Auditor’s point | Video |
| --- | --- | --- | --- | --- |
| SP 1 | `skills/requesting-code-review/SKILL.md:28` · `skills/subagent-driven-development/SKILL.md:243,268-269` | Rewrite | A review based on the last commit can miss earlier work in the same task. Use the recorded starting point. | — |
| SP 2 | `skills/executing-plans/SKILL.md:126,173,226,238` · `skills/writing-skills/SKILL.md:161` | Rewrite | Helpers called directly can fail when packaging strips executable permissions. Name the interpreter. | — |
| SP 3 | `skills/writing-plans/SKILL.md:59,191-194` | Rewrite | A fixed preference for delegation in the header conflicts with the later choice based on task dependencies. | — |
| SP 4 | [`skills/subagent-driven-development/SKILL.md:14-15`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/subagent-driven-development/SKILL.md#L14-L15) · [`skills/executing-plans/SKILL.md:24-25`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/executing-plans/SKILL.md#L24-L25) | Remove | Retest without the one-line limit between tool calls. An earlier cost study motivated it. | Main 1 |
| SP 5 | `skills/subagent-driven-development/implementer-prompt.md:140-141` | Rewrite | Preserve the required report fields and drop the hard limit of fewer than 15 lines. Check the actual implementer tier. | Omitted |
| SP 6 | [`skills/verification-before-completion/SKILL.md:108-114`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/verification-before-completion/SKILL.md#L108-L114) | Rewrite | Tie verification to claims about results. Extending it to every positive remark and handoff may repeat work. | Main 3 |
| SP 7 | [`skills/diagnosing-superpowers/SKILL.md:37`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/diagnosing-superpowers/SKILL.md#L37), [`74`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/diagnosing-superpowers/SKILL.md#L74) | Rewrite | Start with analysts relevant to the complaint and expand if needed. Even narrow cases currently call all seven. | Main 4 |
| SP 8 | `skills/dispatching-parallel-agents/SKILL.md:3,42-45` | Add | Add a size check before delegating tasks that could be finished in a few calls. | Supporting 4 |
| SP 9 | [`skills/writing-skills/references/persuasion-principles.md:15`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/writing-skills/references/persuasion-principles.md#L15), [`19-22`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/writing-skills/references/persuasion-principles.md#L19-L22), [`138`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/writing-skills/references/persuasion-principles.md#L138) | Rewrite | Reserve emphatic wording for demonstrated failures instead of teaching it across whole categories of skills. | Main 2 |
| SP 10 | `skills/using-superpowers/SKILL.md:10-16,33-50` · `skills/brainstorming/SKILL.md:3` | Flag | Strong startup cues could route too many requests. Test missed and extra activations and preserve structural markers. | — |
| SP 11 | `skills/verification-before-completion/SKILL.md:12,35,58,70` · `skills/test-driven-development/SKILL.md:14,37-45` | Flag | Some forceful reminders arose from earlier pressure tests. Check whether those failures recur before weakening reminders. | — |
| SP 12 | `skills/brainstorming/SKILL.md:57,194` | Flag | Compare existing word targets with qualitative guidance. The limits may still serve a verbosity goal. | — |
| SP 13 | `skills/subagent-driven-development/SKILL.md:255-259` · `skills/requesting-code-review/SKILL.md:14-16` | Flag | Several deliberate review layers may overlap. Measure what each catches and check for duplicate reviewers. | — |
| SP 14 | `skills/using-superpowers/references/claude-code-tools.md:14-16` | Flag | The default delegation depth and its configuration need a dated client check. | — |
| SP 15 | `skills/writing-skills/references/anthropic-best-practices.md` · `skills/writing-skills/SKILL.md:20` · `AGENTS.md:44` | Flag | A bundled guidance copy lacks a check date. Its relationship to the project’s own philosophy needs clarification. | — |
| SP 16 | `skills/requesting-code-review/code-reviewer.md` · `skills/subagent-driven-development/references/final-review.md:6-11` | Flag | Callers pass a review package path, but the reviewer template has no dedicated field for the diff file. | — |
| SP 17 | `skills/writing-plans/SKILL.md:192` · `skills/executing-plans/SKILL.md:3` | Flag | The same execution option appears under two names, Native and inline. | — |
| SP 18 | `skills/subagent-driven-development/implementer-prompt.md:102` | Flag | A broad self-assessment question supplies no specific quality criterion. | — |
| SP 19 | `AGENTS.md:5-9,72` | Flag | Contributor guidance mixes forceful tone and an unverified rejection statistic. Its outward-action approvals have stated purposes. | — |

### Run 2 · [Elephant-Goldfish Model at 68238d8](https://github.com/google/elephant-goldfish-model/commit/68238d8db16af931b23c508c6d03bef6f8f16b07)

| ID | Pinned location | Action | Auditor’s point | Video |
| --- | --- | --- | --- | --- |
| EGM 1 | `resources/execution_instructions.md:32-34,50-51` · `skills/egm-brainstorm/SKILL.md:41-87` · `skills/egm-review-loop/SKILL.md` | Flag | The shared rules name readers that use local copies. Aligning them could change which restrictions actually load. | — |
| EGM 2 | [`resources/execution_instructions.md:53-58`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/resources/execution_instructions.md#L53-L58), [`91-103`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/resources/execution_instructions.md#L91-L103), [`113-117`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/resources/execution_instructions.md#L113-L117), [`121-126`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/resources/execution_instructions.md#L121-L126) | Rewrite | State file delivery and tool boundaries once in observable terms. A limit on file actions is easier to check than a ban on planning. | Main 2 |
| EGM 3 | [`skills/egm-draft/SKILL.md:25-62`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/skills/egm-draft/SKILL.md#L25-L62) | Rewrite | Consolidate overlapping instructions to challenge weak assumptions while retaining the reason to avoid empty praise. | Main 2 |
| EGM 4 | `skills/egm-draft/SKILL.md:176-183,192-198,213-220,242-249` | Rewrite | Simplify repeated demands to save the draft separately and keep the full document out of chat. | Omitted |
| EGM 5 | `skills/egm-draft/SKILL.md:101-103` | Remove | A further reminder about showing the summary and link first repeats two existing instructions. | Omitted |
| EGM 6 | `skills/egm-brainstorm/SKILL.md:43-87,109-115` | Rewrite | Reduce repeated emphasis but keep the local readiness gate. This skill needs its own rules because it does not load the shared file. | Supporting 2 |
| EGM 7 | [`skills/egm-drift-report/SKILL.md:90-93`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/skills/egm-drift-report/SKILL.md#L90-L93) | Rewrite | Replace a general call for rigor with a two-way comparison of designs and implementation. | Main 3 |
| EGM 8 | [`agents/synthesizer.md:40`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/agents/synthesizer.md#L40) | Rewrite | Let the caller decide whether to duplicate reviewers. A second pass costs extra and cannot guarantee complete recall. | Main 4 |
| EGM 9 | [`skills/egm-lite/SKILL.md:209-212`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/skills/egm-lite/SKILL.md#L209-L212), [`329-336`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/skills/egm-lite/SKILL.md#L329-L336) | Rewrite | Collect candidates before filtering by importance. Lower-priority findings could then delay approval. | Main 5 |
| EGM 10 | `agents/design_critic.md:3` · `agents/zoom_out.md:20` · `agents/codebase_details.md:3,20` · `agents/structural.md:20` · `skills/egm-lite/SKILL.md:27` | Flag | Aggressive persona labels may encourage excess findings. Check review fixtures before changing the tone. | — |
| EGM 11 | `resources/execution_instructions.md:118-120` · `skills/egm-draft/SKILL.md:27-33,92-95` | Flag | Clarify how a ban on status summaries coexists with the required short note about decisions. | — |
| EGM 12 | `skills/egm-drift-report/SKILL.md:96-97` | Flag | Verify the host’s output limit before relaxing the rule to process files sequentially. | — |
| EGM 13 | `docs/claude.md:8-104,168-187` | Flag | Human installation guidance travels with runtime rules and could be misread as work to perform. | — |
| EGM 14 | `resources/document_standards/implementation-readiness-standard.md:31` | Flag | A numbered phase depends on architecture documentation absent from the shipped package. A test also depends on the wording. | — |

## Reviewer’s cautions

The SP headline counts the nine proposals. Its group totals include overlapping membership. Use the 19 numbered findings, including ten flags. EGM 1 is a flag even though the auditor assigned high confidence. EGM 2–9 comprise seven rewrites and one removal.

SP 4 has a concrete historical rationale in [`docs/superpowers/specs/2026-06-10-strict-cost-sdd-design.md:17`](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/docs/superpowers/specs/2026-06-10-strict-cost-sdd-design.md#L17). That history alone cannot tell us what happens if the cap is removed today. EGM 9 would alter a deliberate, tested filter. Compare [`docs/designs/lite.md:198`](https://github.com/google/elephant-goldfish-model/blob/68238d8db16af931b23c508c6d03bef6f8f16b07/docs/designs/lite.md#L198) and the existing review fixtures before deciding whether the possible gain in recall is worth the extra review burden.

[Method](../method.md) · [Limitations](limitations.md) · [Later Astra comparisons](astra-comparison.md)
