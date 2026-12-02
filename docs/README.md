# Agentproof documentation

This folder holds all documents of the Agentproof project. The [README](../README.md) in the project root stays there, because GitHub shows it on the project page. The README tells you how to install Agentproof, change its settings and build it.

## Start here

| Document | What it gives you | Status |
| --- | --- | --- |
| [about.md](about.md) | What Agentproof is, how it works, what it checks and its known limits today | Current |
| [analysis/replay-2026-12.md](analysis/replay-2026-12.md) | The replay of 79 real sessions on 2 December 2026, and the decision to stop the development | Current |
| [roadmap.md](roadmap.md) | The plan: what is done, what comes next and in which order. Each item has an ID and a status | Closed on 2 December 2026 |

## Background

| Document | What it gives you | Status |
| --- | --- | --- |
| [product-analysis.md](product-analysis.md) | The product strategy of 4 November 2026. It covers the market, the positioning, the production blockers, the ranked ideas, the growth plan, the AI cost and the risks | Current. The roadmap comes from this file |
| [analysis/appendix.md](analysis/appendix.md) | The full product audit, the audit experiments and all judged ideas | Current. Raw results of the analysis |
| [analysis/measure/](analysis/measure/) | The Perl scripts that made the measurements in the analysis. They read the local Claude Code transcripts. They do not change files | Tools |
| [project-description.md](project-description.md) | The first design document of 3 November 2026, and the build log of milestones 1 to 4 with the test report | History. Some parts are old |

## Rules for these documents

- Write all text in ASD-STE100 Simplified Technical English. Use short sentences, the active voice and one meaning for each word.
- An instruction has a maximum of 20 words. A description has a maximum of 25 words.
- Use the terms from the glossary in [about.md](about.md).
- Update [roadmap.md](roadmap.md) when an item starts or ends. The last sections of the roadmap tell you how.
- Put each new document in this folder. Add a line for it to this file.
- Use file names in lowercase letters with hyphens, for example `release-process.md`.
