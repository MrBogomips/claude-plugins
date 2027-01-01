# mrbogomips — Claude Code plugin marketplace

One marketplace for the Claude Code plugins by MrBogomips. Each plugin lives in its own
repository; this repository only lists them.

## Install

```
/plugin marketplace add MrBogomips/claude-plugins
/plugin install <plugin>@mrbogomips
```

From a terminal:

```bash
claude plugin marketplace add MrBogomips/claude-plugins
claude plugin install <plugin>@mrbogomips
```

## Plugins

| Plugin | Repository | What it does |
|--------|------------|--------------|
| `bogoskills` | [MrBogomips/skills](https://github.com/MrBogomips/skills/tree/main/plugins/bogoskills) (`plugins/bogoskills/`) | General-purpose agent skills in one plugin: a method that takes work from its design to its delivery, session habits (done, pause, handoff), decision interviews, and the tools to write and check skills. Invoked as `/bogoskills:<name>`. Formerly `skills` and `skill-maker`: an install of either moves to the new name on its own. The skills for texts, research and images are now in `bogostudio`: install it to keep them. |
| `bogostudio` | [MrBogomips/skills](https://github.com/MrBogomips/skills/tree/main/plugins/bogostudio) (`plugins/bogostudio/`) | Skills for texts, research and images, most of them through other models and agent CLIs: editorial review by a second model, ghost writing, Gemini translation and web research, image generation. Invoked as `/bogostudio:<name>`. |
| `artifacts` | [MrBogomips/artifacts](https://github.com/MrBogomips/artifacts/tree/main/plugins/artifacts) (`plugins/artifacts/`) | Software engineering and project artifacts as self-contained HTML pages with one visual language, light/dark and replaceable themes: entity relationship diagrams, thirteen UML diagram types, an agile planning board, a roadmap whose bars move by hand, a Gantt with the critical path, a risk board and a status report. A page can also be reviewed on an AskStage board. Invoked as `/artifacts:<name>`, or picked up from a plain request. |
| `eng-skills` | [MrBogomips/eng-skills](https://github.com/MrBogomips/eng-skills/tree/main/plugins/eng-skills) (`plugins/eng-skills/`) | Skills and agents for engineering work: technical writing for the audience each text reaches, and documentation impact checks before a branch is delivered; architecture decision records with an archive and a generated index; design and review of HTTP APIs and their OpenAPI contracts, of the exchanges between systems and of data storage; safe migrations in phases; codebase conventions; changes to legacy code in steps that can be checked; testing strategy; simplification of a design before it is built; a domain knowledge base; domain-driven design and clean architecture, with reviews against rule catalogues; CI/CD pipelines (moving to `delivery` in `ops-skills`: use that one for new work). Ships a `documentation-writer` agent and independent reviewer agents that leave the project unchanged. Picked up from a plain request. |
| `filierai` | [MrBogomips/filierai](https://github.com/MrBogomips/filierai) | Designs and maintains the engineering harness of a software project: sets up and keeps up to date the skills, agents and checks a project works with. Depends on `eng-skills` (`>=0.9.0 <1.0.0`), which Claude Code installs from this marketplace along with it. |
| `sec-skills` | [MrBogomips/eng-skills](https://github.com/MrBogomips/eng-skills/tree/main/plugins/sec-skills) (`plugins/sec-skills/`) | Skills for technical security decisions: access control for ASP.NET Core and Spring, with a permission on every operation and a refusal test per permission; a census of personal data with its retention; a threat model kept in one file, covering text an AI agent reads and its tools; a survey and checks of NuGet, Maven and Gradle dependencies. Brings checks that run in the project's CI and a `security-design-reviewer` agent. Invoked as `/sec-skills:<name>`. |
| `ops-skills` | [MrBogomips/eng-skills](https://github.com/MrBogomips/eng-skills/tree/main/plugins/ops-skills) (`plugins/ops-skills/`) | Skills for platform and operations work: CI/CD pipelines, branches and approvals; logs, traces, metrics and service objectives; environments, configuration and running costs; behavior on failure, backups and data retention; gradual rollout, rollback and feature flags; runbooks and postmortems for incidents; performance targets and load measurements. Each skill keeps the project's decisions in a file and brings checks against it; reviews go to the `delivery-reviewer` agent. Invoked as `/ops-skills:<name>`. |
| `ui-skills` | [MrBogomips/eng-skills](https://github.com/MrBogomips/eng-skills/tree/main/plugins/ui-skills) (`plugins/ui-skills/`) | Skills for the frontend flow: design tokens, UI kit, features, mockups to approve before building, throwaway prototypes and checks, on React, TypeScript, Storybook and Playwright; the checks run in CI without the plugin. A `ui-reviewer` agent reviews pull requests for what the checks cannot see. Invoked as `/ui-skills:<name>`. |
| `harness-maker` | [MrBogomips/harness-maker](https://github.com/MrBogomips/harness-maker) | Stands up, assesses and maintains an agentic harness in an existing repo: project-specific agent teams, the skills they use and an orchestrator, with advisors for spec systems, issue trackers and visuals, and a machine check for the tools a harness needs. Invoked as `/harness-maker:<name>`. Formerly `agentic-harness@mrbogomips-harness`: uninstall that and install this. |
| `kaizen` | [MrBogomips/skills](https://github.com/MrBogomips/skills/tree/main/plugins/kaizen) (`plugins/kaizen/`) | Session retrospective: links the errors, reworks and ambiguities of a session to the skills, rules, CLAUDE.md, memory, hooks and settings behind them, and applies only reviewed fixes you authorize; a Stop hook offers it after a session with friction. Invoked as `/kaizen`. Formerly `kaizen@mrbogomips-tools`: uninstall that and install this. |
| `personal-voice` | [MrBogomips/skills](https://github.com/MrBogomips/skills/tree/main/plugins/personal-voice) (`plugins/personal-voice/`) | Writes documents, emails and messages in your tone and lexicon, learns from your revisions and own texts, and maintains the profile with per-item approval. Invoked as `/personal-voice:voice-write`, `voice-learn`, `voice-maintain` (renamed from `write`, `learn`, `maintain` in 1.0.0). Formerly `personal-voice@mrbogomips-tools`: uninstall that and install this. |
| `session-hub` | [MrBogomips/agent-orchestration](https://github.com/MrBogomips/agent-orchestration/tree/main/session-hub) (`session-hub/`) | From a master session in a hub of repositories, starts and controls one child session per repository with a written scope, a model and an effort level; children follow the master's instructions within their task and talk only to the master, which relays the user's decisions, routes out-of-scope requests and keeps a record of them. Invoked as `/session-hub:spawn`, `dispatch`, `setup`. Replaces `spawn-session` from the `skills` plugin. |
| `model-router` | [MrBogomips/agent-orchestration](https://github.com/MrBogomips/agent-orchestration/tree/main/model-router) (`model-router/`) | Picks the model and effort for subagents, child sessions and workflows from one written grid, with task-class tags and per-project defaults. Invoked as `/model-router:choose-model`, `setup`. Measuring and adapting come in later releases. |
| `pm-skills` | [MrBogomips/pm-skills](https://github.com/MrBogomips/pm-skills/tree/main/plugins/pm-skills) (`plugins/pm-skills/`) | Project management skills, optimized for software: small validated registers kept in the project (configuration, tools, team, capacity, stakeholders, risks, decisions, changes, schedule, budget); status reports, minutes, Scrum events, roadmap, flow metrics, forecasts, release plans, estimates, critical path and earned value; agents and hooks. Invoked as `/pm-skills:<name>` (start with `/pm-skills:project-setup`), or picked up from a plain request. |
| `askstage` | [MrBogomips/askstage](https://github.com/MrBogomips/askstage) (`release` branch) | Asks the user's questions on a local board in the browser: the agent writes each question's interface as an HTML page shown in a sandboxed frame and gets the answers back as JSON while it keeps working; the board has a chat with the agent. Needs Node 24.22.1 or later. Docs: [mrbogomips.github.io/askstage](https://mrbogomips.github.io/askstage/). Invoked as `/askstage:askstage`, or picked up from a plain request. |

Claude Code installs a plugin as a whole: `bogoskills@mrbogomips` brings every skill in the set. To
install a single skill, in Claude Code or in another agent, use the
[skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add MrBogomips/skills --skill <name>
```

## Updating

The marketplace does not pin plugin versions: each plugin's version comes from the
`plugin.json` in its own repository. Refresh with:

```
/plugin marketplace update mrbogomips
```

## License

[MIT](LICENSE)
