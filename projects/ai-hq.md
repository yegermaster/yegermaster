# HQ: a team of AI agents that runs my projects with me

**A personal operations system: a notes vault plus a team of AI agents, each with a clear role, that review my projects, debate, and bring me decisions to make.**

> The vault holds private plans, so only the design is shown here.

| | |
|---|---|
| **The problem** | Running several projects at once (a game launch, a web platform, a teaching business) means many small decisions, risks that get forgotten, and no one to push back. |
| **The design answer** | A "board" of specialised Claude agents: a CEO, security, legal, marketing, sales, a gap-closer and an archivist. Each reviews the projects from its own angle. They hold board meetings, argue openly, and the CEO closes with ranked recommendations. |
| **Human in the loop** | The agents never act on their own. Every decision is written as a short question with options and a recommendation, and nothing is sent, bought or published without my explicit approval. |
| **Memory** | Everything lives in a structured vault: one page per project, plus registers of decisions, risks, approvals and commitments, so any new session can pick up where the last one stopped. |

**What I learned designing it**
- Agents need **roles and red lines**, not just prompts. Clear rules about what they may never do made them trustworthy.
- The bottleneck is the human. Decisions had to be rewritten in plain words, with a default, so I could answer quickly.
- Disagreement is a feature: asking agents to debate surfaced risks a single assistant would miss.

**Built with:** Claude (agents, skills and scheduled tasks) · Obsidian · Markdown

[← Back to all projects](../README.md)
