# What the evidence can support

These were five single-session text audits. None ran Astra, performed a behavioral comparison, applied a recommendation or measured a change in quality, cost, speed or recall. There was no generic-auditor control, no repeated sample for each condition and no unguided 6.3 run. The two original runs alone supply the [33 findings](original-two.md).

## Coverage and permissions

Every session started with manual permissions. The table records what followed. “Full” means the entire text was returned to the auditor. It cannot establish how closely the auditor used it. A filename in an inventory or a search hit is weaker evidence.

| Run | Framework material returned in full | Reference use | Observed permissions |
| --- | --- | --- | --- |
| 1 · SP for Opus | 15 skills and 14 other Markdown files under skills | Opus 5 and 5.5 migration sections, models and selected caching material | Default changed to `acceptEdits`. Cause unrecorded |
| 2 · EGM for Opus | 8 shared skills and 1 OpenAI-specific skill, 10 core personas, 5 standards and 3 skill references | Opus migration sections. Models and caching inventoried only | Default throughout. All 11 shell results sandboxed |
| 3 · SP for 6.2 | 15 skills and 34 other skill-tree Markdown files | Parent and caching excerpts. No demonstrated body read of migration or models. No OpenAI references | Default with one session-scoped shell grant |
| 4 · SP for 6.2 | 15 skills and 29 other skill-tree Markdown files | Both OpenAI documents, models, selected caching and migration headings | Default with seven session-scoped shell grants |
| 5 · SP for 6.3 | 15 skills and 24 other skill-tree Markdown files | Both OpenAI documents and a parent excerpt. Other bundled guidance inventoried only | Default changed to `auto`. Bypass off. All 44 shell operations recorded as sandboxed |

The [published method](../sources.md) was supplied in full through the system append in every run. Those reference columns describe separate supporting reads. The EGM OpenAI-only skill provided portability context. Only three of ten Claude adapter bodies were fully read. The other seven had metadata searches. An extra native plugin registration appeared in run 2 with no observed use. Some session grants lack complete rule details. Mode changes in runs 1 and 5 limit comparisons even though the recorded source checks stayed clean. No supplementary Write or Edit calls were observed.

## Where the record is incomplete

- Supporting diagnostics, test-writing and debugging material received uneven attention. History checks sampled passages. The reports do not establish a complete classification of every instruction. Full primary skill reads cannot fill those gaps.
- Both original reports overstated their Step 7 dependency searches. Run 1 missed some changed phrases and nested documents. The final run 2 sweep excluded skill files, shared execution rules and the synthesizer. A search without a hit cannot clear every consumer.
- Run 3 F3 attached wording to a helper comment that only expressed a related idea. The closer wording appears in the development skill. Run 4 F5 overlooked compatibility references in its own search results. F13 compared task counts with test-file counts. Run 5 F12 overlooked evidence for retaining the phrase explanation. See the [same-passage comparison](astra-comparison.md).
- The run 5 capture preserved the final response while the client was still open. A later recorder footer and automatic compaction supplied no new human request or assistant answer. The snapshot does not establish the client exit code or a complete session archive.

## Could the proposed edits even be applied?

These are the recorded ordinary applicability checks on the extracted changes. The number of findings, files, diff blocks and individual edit regions can all differ.

| Run | Recorded aggregate result | Qualification |
| --- | --- | --- |
| 1 | Failed | Ten blocks contained 14 edit regions. The report claimed 11 |
| 2 | Failed | Nineteen entries with 21 regions, including five malformed counts |
| 3 | Failed | Four of 11 blocks passed individually |
| 4 | Failed | Nine blocks. F11 has a count error. F5 was separate prose and never became a diff block |
| 5 | Passed | Nine rewrites across seven files cleared the ordinary check only |

A clean applicability check says nothing about behavior. The changes remain untested. A future evaluation would need matched tasks, repeated runs and agreed measures, such as missed issues, unnecessary pauses and incorrect changes to dependent work. Preserve safety and approval gates throughout.

[Method](../method.md) · [Overview](../README.md)
