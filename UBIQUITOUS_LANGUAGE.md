# Ubiquitous Language

The canonical vocabulary of Decepticon as used by its documentation and code.
Each term is defined once, in the words the project itself uses; the "aliases
to avoid" column lists words that occur in the repository but must not be used
as if they meant the same concept.

Primary sources: [extension contract](docs/design/extension-contract.md) and
[workflow authoring](docs/design/workflow-authoring.md) for the extension
layers; [engagement session contract](docs/design/engagement-session-contract.md),
[RoE provisioning](docs/roe-provisioning.md) and [agents](docs/agents.md) for
the execution lifecycle, roles and middleware slots;
[Plan workflow](docs/design/planning-workflow.md) for planning;
[RELEASE.md](RELEASE.md) and [CI workflow](.github/workflows/ci.yml) for the
release, CI and verification terms.

## Capability and extension layers

Ownership of the extension surfaces is fixed by the
[extension contract](docs/design/extension-contract.md).

| Term                    | Definition                                                                                                       | Aliases to avoid                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **Capability core**     | The stable layer owning one role's contract, tool and environment boundaries, scope limits and truthful evidence handling. | extension, plugin, agent prompt         |
| **Reusable knowledge**  | Technical methods, interpretation rules, schemas, templates and local diagnostic procedures published as a `SKILL.md` asset. | skill package, knowledge base, doc     |
| **Business workflow**   | A catalog `WORKFLOW.md` document defining business intent, stage dependencies, role assignments, acceptance artifacts and closure. | pipeline, playbook, workflow template  |
| **Planning workflow**   | The business workflow whose declared `purpose: planning` and empty stage list make it usable only by the planning capability. | plan mode, plan workflow, draft plan   |
| **OPPLAN**              | The versioned ledger owning objective IDs, dependencies, revision, dispatch readiness, outcomes and evidence.        | plan, task list, backlog               |
| **Client adapter**      | The surface translating operator launch context into trusted configuration and driving thread/run lifecycle and presentation. | client, frontend, UI                |
| **Role**                | A registered specialist capability identified by a role ID and a declared `RoleSpec.purpose`.                      | agent, assistant, persona              |
| **Orchestrator**        | The role that reads the OPPLAN, dispatches objectives to specialists and tracks status transitions.               | coordinator, dispatcher, manager        |
| **Plugin bundle**       | A package contribution adding roles, prompts or middleware that may replace or disable named middleware slots.      | plugin, extension, add-on               |
| **Middleware slot**     | A named position in the fixed middleware assembly order that a role opts into through the per-role slot map.        | middleware, hook, filter                |
| **Safety-critical slot**| A middleware slot whose replacement or disabling requires the explicit safety-override environment flag.          | guardrail, safety middleware            |

## Execution and planning lifecycle

| Term                     | Definition                                                                                                                | Aliases to avoid                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| **Engagement**           | The operator-scoped unit of authorized work identified by an `engagement_name` slug and bound to one workspace.            | campaign, project, tenant            |
| **Workspace**            | The trusted directory bound to the engagement at `/workspace` and carrying the canonical `plan/roe.json`.                  | folder, mount, volume                |
| **Session**              | The LangGraph thread bound to an engagement and workspace, identified by `thread_id`.                                      | conversation, chat, trace session    |
| **Run**                  | One execution attempt on a session, identified by `run_id`.                                                                | turn, step, CI run                   |
| **Mode**                 | The operator-visible surface selection (Red, Plan, Blue) that never supplies authority.                                     | purpose, role, phase                 |
| **Purpose**              | The registered role declaration `execution`, `planning` or `observation` deciding which workflow family a role may resolve. | mode, intent, kind                   |
| **Stage**                | A declared step of a `WORKFLOW.md` that templates work but is not itself an objective.                                      | task, step, phase                    |
| **Objective**            | A live OPPLAN unit of work with an ID, dependencies, revision, readiness and outcomes, bound to a stage.                    | task, stage, todo                    |
| **Workflow pin**         | The immutable snapshot of a workflow document's complete source, ID, version and SHA-256 held in protected checkpoint state. | workflow snapshot, workflow hash, lock |
| **Acceptance artifact**  | A file a stage must produce before its work counts as complete.                                                            | artifact, output file                 |
| **Evidence**             | The durable artifact or pointer substantiating a claim, kept on disk or in the graph rather than in agent memory.            | proof, output, log                   |
| **Finding**              | The canonical record of a claim carrying `result_kind`, `verification_status` and `report_status`.                         | issue, bug, vulnerability             |
| **`result_kind`**        | The classification of a finding: `vulnerability`, `observation`, `negative_result` or `hypothesis`.                          | type, category, status               |
| **Coverage**             | The explicit statement of what was tested and found empty, produced when a stage yields zero candidates.                    | gap, leftover                        |
| **Trace store**          | The per-session JSONL record of bounded specialist observations that other agents can search without reading transcripts.   | log, journal, telemetry              |
| **Fresh context window** | The rule that each objective runs in a clean context, with findings persisted to disk and the graph instead of agent memory. | context hygiene, reset               |

## Authorization and safety

| Term                       | Definition                                                                                                       | Aliases to avoid                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| **RoE**                    | The operator-provisioned Rules of Engagement document at canonical `plan/roe.json` defining an engagement's authorized scope. | scope, policy, contract         |
| **Machine enforcement**    | The `machine_enforcement` block inside the RoE listing machine-resolved targets and enforced windows, failing closed when absent. | machine scope, allowlist, guard |
| **Authorization reference**| The signed-authorization pointer recorded in the RoE that the operator attests to when importing scope.            | approval, consent, sign-off        |
| **Operator approval**      | The human confirmation gating a high-impact action or the publication of a planning bundle.                          | approval marker, red approval       |
| **HITL gate**              | The opt-in middleware suspending a high-impact action until a human authorizes it.                                  | human-in-the-loop, approval        |
| **Untrusted output**       | Tool output an attacker can influence, quarantined in an envelope before it reaches the model.                       | tainted output, injection           |

## Release, CI and verification

| Term                     | Definition                                                                                                              | Aliases to avoid                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **OSS version**          | The SemVer version of the published packages and launcher, supplied by an immutable git tag.                            | release, image version          |
| **SaaS identifier**      | The independently versioned identifier of a hosted product or image channel, unrelated to the OSS version.               | version, build                  |
| **Immutable tag**        | The `vMAJOR.MINOR.PATCH` tag that is never moved, reused or overwritten after creation.                                 | version tag, release tag        |
| **Release candidate**    | The unpublished build produced from a tag, recorded by `release-candidate.txt` and the image digest manifest.            | draft release, build            |
| **Published release**    | A candidate that passed qualification and was published to PyPI, GHCR and GitHub Releases.                             | release, launch                 |
| **Changelog entry**      | A single line under `## [Unreleased]` generated from a merged PR's title and number.                                   | release note, changelog line    |
| **Changelog sync PR**    | The single dedicated `docs(changelog): sync` PR regenerating the Unreleased entries.                                    | changelog bot, sync PR          |
| **CI aggregation**       | The `ci-ok` job folding every lane's conclusion into one merge-blocking result, accepting only `success` and `skipped`. | gate, ci-ok result, merge check |
| **Lane**                 | One scope-gated CI job whose execution depends on which paths the change touched.                                        | job, stage, workflow            |
| **Required check**       | The protected status check that branch protection demands on a pull request, currently the single aggregation result.    | status check, protection        |
| **Intentional skip**     | A lane ending `skipped` because its path-gated scope was untouched, which CI aggregation counts as a pass.                | skipped job, neutral            |
| **Abandoned run**        | A run whose conclusion is `abandoned`, such as one whose runner was never assigned, which CI aggregation fails closed on. | stale run, incomplete run       |
| **Channel**              | The published image track (`latest`, `stable`) a user installs from, with `stable` gated by age and explicit approval.    | update channel, track           |
| **Qualification**        | The recorded evidence that a candidate's artifacts and the actual product behave as claimed.                            | verification, certification      |
| **Task worktree**        | An isolated Git checkout used for one task, sharing one Cargo target across the worktrees of a clone.                   | workspace, sandbox, branch      |
| **Build slot**           | The coordinator serializing Rust compilation so one worktree cannot evict another's cache.                               | build lock, slot                |
| **Shared Cargo target**  | The single `decepticon-cargo-target` directory under the Git common directory holding dependency artifacts.              | cargo cache, target dir          |
| **WSL product**          | The installed product running under the Windows Subsystem for Linux, qualified directly on that host.                    | windows build, linux product     |

## Relationships

- A **Business workflow** is pinned into a **Session** as a **Workflow pin**; a **Planning workflow** pins separately and never resolves as an execution workflow.
- The **Stages** of a pinned workflow template **Objectives** in the **OPPLAN**; a stage ID is not an objective ID.
- The **Orchestrator** owns the **OPPLAN**; the planning capability owns no objective and cannot rewrite the **RoE**.
- A **Role** declares one **Purpose**; the operator's **Mode** never changes the purpose.
- Each **Objective** produces **Evidence**, and the **Finding** derived from it carries a `result_kind` and a `verification_status`.
- Proof, independent verification by a different role, and reporting are ordered and none of the three may be skipped; a completed unrelated finding satisfies no other finding's verification prerequisite.
- Zero candidates produce **Coverage**, never an invented finding.
- The **RoE** supplies the **Machine enforcement** that gates tools, and **Operator approval** gates individual actions; neither is created by skill retrieval or workflow selection.
- Every **Session** belongs to exactly one **Engagement** and one **Workspace**; a **Run** is one attempt on that session.
- An **OSS version** is cut by an **Immutable tag** and produces a **Release candidate**; the **SaaS identifier** moves independently of it.
- **CI aggregation** folds every **Lane** result into the single **Required check**; an **Intentional skip** passes and an **Abandoned run** fails closed.

## Example dialogue

> **Dev:** "I added a stage to `red-team`'s `WORKFLOW.md` that calls `osint_operator`. Can the orchestrator run it directly?"

> **Domain expert:** "No. That stage only *templates* work. The orchestrator still creates an **Objective** in the **OPPLAN**, and the **Stage** ID is not an objective ID — bind them, or dispatch will not find a target."

> **Dev:** "The objective came back `BLOCKED` because a prior finding was already verified. Can I reuse it?"

> **Domain expert:** "No. A completed unrelated finding satisfies no other finding's verification prerequisite. Each canonical **Finding** needs its own proof, its own independent verification, and its own **Evidence**."

> **Dev:** "The stage produced nothing — the target had no open ports. I want to close the stage as passed."

> **Domain expert:** "Record **Coverage** instead: an explicit no-findings summary. Zero candidates are a result, not a missing artifact. A cancelled stage is not a passed stage."

> **Dev:** "I am adding a new planner role, so the operator picks Plan and my workflow gets selected automatically."

> **Domain expert:** "Then you have conflated **Mode** and **Purpose**. The operator's **Mode** grants no authority and selects no workflow. Your role must declare `purpose: planning` and be resolved through `planning_workflow_id`/`planning_workflow_version`, pinned separately from the execution workflow."

> **Dev:** "The new workflow is in the catalog, but the running session still executes the old stage list."

> **Domain expert:** "Expected. The **Workflow pin** holds the complete source, ID, version and SHA-256 of the document as selected. Catalog edits affect new sessions; a resume keeps the pinned source."

## Flagged ambiguities

- **"agent"** covers the orchestrator, the standalone planner, the specialist sub-agents and the LLM runtime itself. Use **Role** for a registered capability, **Orchestrator** for the role that owns the OPPLAN, and reserve "agent" for the runtime that executes a role.
- **"workflow"** is used for a `WORKFLOW.md` business workflow, a `purpose: planning` planning workflow, and a GitHub Actions workflow under `.github/workflows/`. Always say **Business workflow**, **Planning workflow** or **CI workflow**.
- **"version"** covers the OSS SemVer version, the SaaS or image identifier, and a workflow document's own `version:` field. Say **OSS version**, **SaaS identifier** or **document version**; the OSS version is supplied by the **Immutable tag**, never by a commit.
- **"release"** covers an unpublished **Release candidate**, a published **Published release**, and a rehearsal. A merged PR is neither.
- **"session"** covers the LangGraph thread (**Session**) and the per-session file used by the **Trace store**. Say **trace session** for the latter.
- **"run"** covers an agent execution attempt (**Run**) and a GitHub Actions run. Say **CI run** for the latter.
- **"scope"** covers the RoE's authorized targets, the tool permission set and the middleware scope limits. The RoE's is **RoE scope**; the tool one is **tool scope**.
- **"finding"** covers the scanner's unverified **Candidate**, the canonical **Finding**, and a Blue-side **Observation**. Prefer **candidate** before verification and keep `result_kind: observation` distinct from a finding.
- **"graph"** covers the engagement **attack graph**, the Skillogy catalog, and the LangGraph state machine. Say **attack graph** for the typed KG, **catalog** for Skillogy.
- **"approval"** is retired for Red scope (`/mode red approve` no longer exists) and still live for **Operator approval** and the **HITL gate**. Never describe creating or provisioning scope as an approval; scope comes from the **RoE**.
- **"verification"** is used for finding verification, CI verification and release qualification. Say **independent verification** for the `finding_verifier` role and **Qualification** for release evidence.
- **"catalog"** covers the workflow catalog and the Skillogy catalog. They are separate registries with separate synchronization paths.
