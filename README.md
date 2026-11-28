# Agent skills collection

Source repositories requested on October 28 and November 28, 2026. Repeated links are listed once. This repository catalogs upstream projects; their code and licenses remain with their authors.

## Repositories

| Repository | Purpose | Local status |
| --- | --- | --- |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 45 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. | 1/1 skills present. |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages | 1/1 skills present. |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production-grade engineering skills for AI coding agents. | 25/25 skills present (installed plugin). |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 🪨 why use many token when few token do trick. Viral skill + proxy for coding agents that cuts 65% of tokens by talking like a caveman. | 22/22 skills present. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for building professional UI/UX across multiple platforms. | 7/7 skills present. |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls. | 1/1 skills present. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agents directory. | 38/38 skills present. |
| [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development methodology that works. | 15/15 skills present. |
| [blader/humanizer](https://github.com/blader/humanizer) | Agent skill that removes signs of AI-generated writing from text | 1/1 skills present. |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store. | Existing graphify skill and CLI present. |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Turn any idea, plan, or codebase into a beautiful interactive diagram. An agent skill for Claude Code, Codex, and more. | 1/1 skills present. |
| [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | Landing page design skills. | 1/1 skills present. |
| [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | LIST OF ALL MY JAILBREAKS | Reference only: no SKILL.md or installable Codex skill. |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Concise, action-first replies with numbered steps and fewer tangents. | Installed for Codex. |
| [datalab-to/omni_parse_bench](https://github.com/datalab-to/omni_parse_bench) | Document parser benchmark. Reference entry; use when evaluating document parsing, not as a general coding skill. | Reference only; benchmark not installed or run. |
| [github/spec-kit](https://github.com/github/spec-kit) | Specification workflow toolkit. Candidate for structured feature work; inspect its process templates before integration. Its internal contributor skills are not the toolkit itself. | Candidate toolkit; not installed or run. |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | Skill optimization framework. Optional experiment; validate on representative held-out tasks before adoption. Session harvesting and memory changes require deliberate configuration. | Candidate optimization framework; not installed or run. |
| [JustVugg/colibri](https://github.com/JustVugg/colibri) | Local MoE inference engine. Reference entry; compare measured performance and model support with llama.cpp for the target hardware. | Reference only; inference engine not installed or run. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Agent skills and harness collection. Strong candidate source; select and review individual relevant skills. Avoid importing every hook, agent, and integration by default. | ECC plugin already present locally; no new installation or execution. |
| [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) | Enterprise ontology framework. Task-specific reference for governed data semantics and analytics; not a replacement for codebase graph extraction. | Reference only; framework not installed or run. |
| [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Autonomous security testing platform. Reference entry for authorized security testing projects; not a default coding skill. | Reference only; platform not installed or run. |
| [AEndrix03/Graft](https://github.com/AEndrix03/Graft) | Persistent agent memory. Smaller-adoption candidate. Compare against the already installed memory integration before adding another memory system. | Candidate memory tool; not installed or run. |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | LLM API aggregation service. Optional infrastructure reference. Review routing, provider behavior, and credential handling before configuration. | Reference only; API service not installed or run. |
| [DNRaina/Learning-Resources](https://github.com/DNRaina/Learning-Resources) | Educational resource collection. Learning reference; not a general code implementation skill. | Learning reference; not an implementation skill. |

## Source review and selection

The November 28 additions were checked against live GitHub metadata. See [the review](docs/source-review.md) for stars, activity, alternatives, limitations, and commit-pinned evidence, and [the selection policy](CONTRIBUTING.md) before adopting any skill. Archify and Graphify were already listed and are retained without duplicate entries.

This catalog includes skills, toolkits, services, and learning resources; a source link does not install or approve its code. Local status records this workstation at the time of the update, not a portable installation guarantee.

## Installation notes

- Skills are installed locally for Codex, outside this catalog repository.
- Existing installations were preserved, including the agent-skills plugin.
- Added missing skills: diagram-design, humanizer, landing-page-design, slides, and i-have-adhd.
- Existing versions were not upgraded or overwritten. Presence checks do not certify runtime compatibility or audit third-party code.
- CLI tools, proxies, optional services, and repository development skills were not installed.
- The jailbreaks repository is included as a source link only; it provides no installable skill.
- Newly installed skills become available on the next Codex turn.

## Attribution

Follow each linked repository for its current documentation, license, and updates.