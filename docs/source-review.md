# Source review: November 28, 2026

Snapshot date: November 28, 2026 (Asia/Calcutta). Repository metadata was fetched from the authenticated GitHub API. Counts change over time; commit-pinned evidence is recorded in [source-metadata.json](source-metadata.json). Recommendations below are preliminary triage, not demonstrated performance rankings.

## Requested repositories and existing diagram skills

| Source | Stars | Last repository push (UTC) | License reported by API | Classification |
| --- | ---: | --- | --- | --- |
| [datalab-to/omni_parse_bench](https://github.com/datalab-to/omni_parse_bench) | 222 | 2026-11-28 | Apache-2.0 | Document parser benchmark |
| [github/spec-kit](https://github.com/github/spec-kit) | 152,331 | 2026-11-26 | MIT | Specification workflow toolkit |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 19,325 | 2026-11-23 | MIT | Skill optimization framework |
| [JustVugg/colibri](https://github.com/JustVugg/colibri) | 53,747 | 2026-11-27 | Apache-2.0 | Local MoE inference engine |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 311,889 | 2026-11-23 | MIT | Agent skills and harness collection |
| [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) | 15,767 | 2026-11-26 | Apache-2.0 | Enterprise ontology framework |
| [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | 35,183 | 2026-11-13 | MIT | Autonomous security testing platform |
| [AEndrix03/Graft](https://github.com/AEndrix03/Graft) | 81 | 2026-11-14 | Apache-2.0 | Persistent agent memory |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 59,323 | 2026-11-27 | MIT | LLM API aggregation service |
| [DNRaina/Learning-Resources](https://github.com/DNRaina/Learning-Resources) | 39 | 2026-11-20 | MIT | Educational resource collection |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 100,982 | 2026-11-27 | Apache-2.0 | Diagram and explainer skill |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 154,288 | 2026-11-27 | Apache-2.0 | Codebase knowledge graph skill |

## Recommendations

These are fit-based recommendations for future evaluation, not approvals to execute downloaded code.

- **[datalab-to/omni_parse_bench](https://github.com/datalab-to/omni_parse_bench):** Reference entry; use when evaluating document parsing, not as a general coding skill.
- **[github/spec-kit](https://github.com/github/spec-kit):** Candidate for structured feature work; inspect its process templates before integration. Its internal contributor skills are not the toolkit itself.
- **[microsoft/SkillOpt](https://github.com/microsoft/SkillOpt):** Optional experiment; validate on representative held-out tasks before adoption. Session harvesting and memory changes require deliberate configuration.
- **[JustVugg/colibri](https://github.com/JustVugg/colibri):** Reference entry; compare measured performance and model support with llama.cpp for the target hardware.
- **[affaan-m/ECC](https://github.com/affaan-m/ECC):** Strong candidate source; select and review individual relevant skills. Avoid importing every hook, agent, and integration by default.
- **[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology):** Task-specific reference for governed data semantics and analytics; not a replacement for codebase graph extraction.
- **[vxcontrol/pentagi](https://github.com/vxcontrol/pentagi):** Reference entry for authorized security testing projects; not a default coding skill.
- **[AEndrix03/Graft](https://github.com/AEndrix03/Graft):** Smaller-adoption candidate. Compare against the already installed memory integration before adding another memory system.
- **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi):** Optional infrastructure reference. Review routing, provider behavior, and credential handling before configuration.
- **[DNRaina/Learning-Resources](https://github.com/DNRaina/Learning-Resources):** Learning reference; not a general code implementation skill.
- **[tt-a1i/archify](https://github.com/tt-a1i/archify):** Retain as a task-specific candidate for diagrams. Installed instructions were inspected; no renderer or external scripts were executed.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify):** Retain for explicit /graphify and structural exploration. Installed instructions were inspected; no extraction or installation was run.

## Comparison sources

Existing local skills and vendor-maintained sources are useful starting points. No alternative is declared universally better without task-specific measurements.

| Source | Stars | Comparison |
| --- | ---: | --- |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 120,801 | Compare individual engineering workflows with ECC; locally installed copies already exist. |
| [anthropics/skills](https://github.com/anthropics/skills) | 201,537 | Compare relevant document and other skills; verify each skill license before copying because the repository API does not identify one blanket SPDX license. |
| [openai/skills](https://github.com/openai/skills) | 29,185 | Compare Codex-specific workflows first where relevant; inspect file-level licenses before redistribution. |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 136,452 | Larger-adoption comparison for colibri; choose by model support, hardware, memory, and measured performance rather than stars. |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 97,716 | Comparison for serving workloads; different deployment tradeoffs from a local tiered MoE inference engine. |
| [microsoft/graphrag](https://github.com/microsoft/graphrag) | 36,771 | Comparison for document graph retrieval; README says largely in maintenance mode. Do not prefer it merely because of name recognition. |

## Review limits

- Scope: repository metadata, README excerpts, installed Archify and Graphify instructions, and selected upstream instruction excerpts. This was not a complete source, dependency, security, or license audit.
- No new upstream package, hook, service, installer, optimization loop, inference engine, or security testing platform was installed or executed.
- GitHub Trending could not be fetched. Current trending placement and star growth are unverified; repository badges and total stars are not proof of either.
- A recent repository push is an activity signal; it does not establish release quality, support responsiveness, or passing tests.
- `skill_paths` lists discovered files named `SKILL.md`; some are repository contributor workflows rather than portable end-user skills. Counts are not installation claims.
- API license identifiers are discovery metadata. Follow upstream notices and per-file terms before redistribution; benchmark data may have separate terms from code.
- All ten requested sources are retained in the catalog. Inclusion records interest; it does not imply adoption. Smaller adoption is a reason for closer evaluation, not evidence that a project is defective.
