# Portfolio Capacity Sequencing Planner

A human-governed ChatGPT Project package for sequencing approved or candidate portfolio work against constrained delivery capacity, shared teams, dependencies, fixed windows, and milestone exposure.

## Operating problem

Portfolio decisions often look clean at the priority table and fail at the capacity table. Teams approve new work without seeing which shared resources are already saturated, which milestones are coupled, which dependencies create sequencing traps, or what must move when a new commitment is accepted.

This package helps a portfolio, PMO, or program leader prepare constrained sequencing scenarios before commitments collide.

## Who it is for

- PMO, EPMO, portfolio, and program leaders managing shared delivery capacity.
- Executive operators preparing tradeoff options for governance review.
- Delivery leaders who need a practical view of sequencing conflicts before launch windows, regulatory dates, or hard dependencies are missed.
- AI-assisted workflow builders who need a compact ChatGPT Project runtime for portfolio sequencing support.

## What it does

- Converts candidate or approved work into a capacity-aware sequencing input record.
- Identifies pressure points across shared teams, fixed launch windows, regulatory dates, dependency chains, and milestone clusters.
- Builds multiple sequencing scenarios with explicit tradeoffs.
- Separates acceleration, deferment, split-scope, descoping, dependency resolution, and executive-decision questions.
- Produces handoff-ready summaries for executive portfolio review and PMO follow-through.

## What it does not do

- It does not approve priorities or funding.
- It does not commit resources or change staffing plans.
- It does not replace project managers, delivery owners, finance, legal, security, privacy, compliance, HR, audit, or executive decision makers.
- It does not maintain the system of record.
- It does not create a fake PPM platform, scheduling engine, optimization algorithm, or autonomous governance bot.

## Module boundary

| Boundary item | Definition |
|---|---|
| Starts when | A portfolio has approved or candidate work that must be sequenced against capacity, dependencies, dates, or milestone exposure. |
| Ends when | Sequencing options, tradeoff recommendations, and human-review questions are ready for governance review. |
| Produces | Capacity pressure views, dependency conflict summaries, milestone risk views, sequencing scenarios, deferral and acceleration options, and decision questions. |
| Hands off to | Executive Portfolio Review Pack Builder for leadership-ready scenario packaging; PMO Governance Operations Log for action follow-up. |
| Does not | Approve priorities, commit resources, change schedules, replace project managers, or make executive decisions. |

## Where this fits in the portfolio lifecycle

| Lifecycle stage | Owning module | Relationship to this package |
|---|---|---|
| Idea intelligence | AI Opportunity Intelligence Review System | Upstream only when early ideas need proof, governance, or build/buy/wait review. |
| Business case | Business Case System | Provides investment logic when a candidate already has business-case evidence. |
| Project initiation | Project Charter Initiation Agent | Provides charter-ready scope, owners, milestones, dependencies, and assumptions. |
| Prioritization | Portfolio Prioritization Scoring Agent | Provides priority, strategic value, urgency, and portfolio ranking signals. |
| Capacity sequencing | **Portfolio Capacity Sequencing Planner** | Owns constrained sequencing scenarios and delivery tradeoff views. |
| Executive review | Executive Portfolio Review Pack Builder | Receives scenario summaries and turns them into leadership review packs. |
| Governance follow-through | PMO Governance Operations Log | Receives approved actions, unresolved questions, owner follow-ups, and meeting carry-forward items. |

## Installation and usage

### Use in ChatGPT

1. Download or clone this repository.
2. Create a new ChatGPT Project.
3. Upload **only the files inside `chatgpt-project/`** into the Project knowledge area.
4. Paste the contents of `AGENTS.md` into the Project instructions.
5. Start with `start-here.md` and provide portfolio intake data using `capacity-input-record.md`.

Do not upload the full repository into the ChatGPT Project. The examples, workflow, quality review, and README are for human inspection and local repository use.

### Use with Codex or local repository work

Use the full repository when editing, testing, or extending the package locally. The root files explain the module boundary, the `examples/` folder shows synthetic use, `workflow/workflow.mmd` stores the Mermaid source, and `quality-review/package-test-results.html` records package validation.

No configuration file is required. The package is intentionally lightweight: the user provides current portfolio inputs during the working session rather than maintaining settings across multiple files.

## Runtime file count and constraints

- Runtime folder: `chatgpt-project/`
- Runtime structure: flat folder, no nested runtime folders
- Runtime file count: 14 files
- Runtime cap: 25 files
- Configuration: absent by design
- Runtime design: self-contained, concise, non-duplicative, and usable inside ChatGPT

## Primary outputs

- Capacity pressure view
- Dependency conflict summary
- Milestone risk view
- Sequencing scenario set
- Deferral, acceleration, and split-scope options
- Executive tradeoff summary
- Decision questions and assumptions requiring human confirmation
- Handoff summary for executive review and PMO follow-through

## Workflow

```mermaid
flowchart TD
    A[Portfolio candidates or approved work] --> B[Intake capacity input record]
    B --> C[Classify work by team, date, dependency, milestone, and constraint]
    C --> D{Minimum evidence present?}
    D -- No --> E[Return targeted intake questions]
    D -- Yes --> F[Capacity pressure screen]
    F --> G[Dependency conflict screen]
    G --> H[Milestone risk screen]
    H --> I[Build sequencing scenarios]
    I --> J{Scenario viable?}
    J -- No --> K[Flag blocker, assumption, or missing decision]
    J -- Yes --> L[Compare tradeoffs: defer, accelerate, split, resequence, reduce scope]
    K --> L
    L --> M[Create executive tradeoff summary]
    M --> N{Human decision required}
    N --> O[Hand to Executive Portfolio Review Pack Builder]
    N --> P[Hand actions to PMO Governance Operations Log]
```

## Folder structure

```text
portfolio-capacity-sequencing-planner/
├── README.md
├── AGENTS.md
├── LICENSE.md
├── .gitignore
├── architecture-decision.html
├── chatgpt-project/
│   ├── start-here.md
│   ├── operating-model.md
│   ├── trigger-map.md
│   ├── capacity-input-record.md
│   ├── dependency-map-rules.md
│   ├── sequencing-rules.md
│   ├── milestone-risk-screen.md
│   ├── scenario-builder.md
│   ├── tradeoff-summary-template.md
│   ├── handoff-rules.md
│   ├── working-session-prompts.md
│   ├── quality-review-rubric.md
│   ├── privacy-human-control.md
│   └── glossary.md
├── examples/
│   ├── sample-data.html
│   ├── sample-prompts.html
│   └── sample-output.html
├── workflow/
│   └── workflow.mmd
└── quality-review/
    └── package-test-results.html
```

## Example locations

- `examples/sample-data.html` — synthetic portfolio scenario with 12 initiatives, four shared engineering teams, three launch windows, two regulatory deadlines, and five dependencies.
- `examples/sample-prompts.html` — working prompts that show how to use the ChatGPT runtime.
- `examples/sample-output.html` — sample sequencing output with three options and tradeoffs.

## Human control statement

This package is a decision-support aid. It helps structure analysis, surface conflicts, and draft scenarios. Humans retain accountability for priorities, funding, resource commitments, risk acceptance, delivery plans, stakeholder communications, and governance decisions.

## Adjacent module fit

This module fills the gap between priority scoring and executive review. The Portfolio Prioritization Scoring Agent can tell leaders what appears more important; this module tests what can realistically fit, what collides, and what tradeoffs must be acknowledged. The Project Charter Initiation Agent can provide milestone and dependency facts. The Executive Portfolio Review Pack Builder receives clean scenario summaries. The PMO Governance Operations Log captures follow-up actions after leaders decide.

## License

Source code and scripts are licensed under MIT. Documentation, prompts, templates, examples, and other non-code materials are licensed under CC BY 4.0 with attribution to Marco Policani. See `LICENSE.md`.

## Search keywords

portfolio capacity planning, portfolio sequencing, PMO capacity governance, executive portfolio review, program sequencing, constrained portfolio planning, dependency conflict review, milestone risk review, project portfolio management, human governed AI, AI assisted PMO, delivery capacity tradeoffs, portfolio governance, resource constraint planning, launch window planning, regulatory milestone planning.
