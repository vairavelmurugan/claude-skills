# claude-skills

Claude Code skills, kept in `.claude/skills/`. Claude loads them automatically in any
session started on this repository.

All skills come from [anthropics/skills](https://github.com/anthropics/skills)
(commit `c82f95b`) and keep their own `LICENSE.txt` (Apache 2.0). See
`THIRD_PARTY_NOTICES.md` for bundled third-party code.

| Group | Skill | What it does |
|---|---|---|
| Documents | `docx` | Create, read and edit Word documents |
| | `pdf` | Read, merge, split, fill and create PDFs |
| | `pptx` | Create, read and edit PowerPoint decks |
| | `xlsx` | Create, read and edit spreadsheets |
| Design & web | `frontend-design` | Distinctive visual design for UI |
| | `canvas-design` | Posters and static art as PNG/PDF |
| | `theme-factory` | Apply colour/font themes to slides, docs and pages |
| | `web-artifacts-builder` | Multi-component React/Tailwind/shadcn artifacts |
| | `webapp-testing` | Test local web apps with Playwright |
| | `algorithmic-art` | Generative art with p5.js |
| | `brand-guidelines` | Anthropic's brand colours and typography |
| Building with AI | `claude-api` | Claude API / Anthropic SDK reference |
| | `mcp-builder` | Build MCP servers (Python or TypeScript) |
| | `skill-creator` | Create, test and improve skills |
| Writing & other | `internal-comms` | Status reports, updates, newsletters, FAQs |
| | `academy-guide` | Points to matching Claude Academy courses |
| | `discernment-nudge` | Follow-up questions to check advice or drafts |
| | `slack-gif-creator` | Animated GIFs sized for Slack |

`doc-coauthoring` is not included: it is the only skill in anthropics/skills without a
license file.

## Using a skill elsewhere

Copy its folder into another project's `.claude/skills/`, or into `~/.claude/skills/`
to have it in every project.
