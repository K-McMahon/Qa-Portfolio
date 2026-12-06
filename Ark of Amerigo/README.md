<p align="center">
  <img src="assets/ark-of-amerigo-hero.svg" alt="Official Ark of Amerigo banner with atmospheric ruins, mountains, a glowing sun, and teal project lettering" width="100%" />
</p>

<p align="center"><strong>SPIKE N SURGE · IN DEVELOPMENT · QA &amp; REGRESSION TESTING · AI-ASSISTED SDLC / STLC</strong></p>

# Ark of Amerigo | Building a Living World, Testing Every Step

**Ark of Amerigo** is an original, simulation-first survival RPG set in a post-collapse, alternate-history Amerigo. The idea is to build a persistent world where people have their own knowledge, needs, relationships, ambitions, and choices. A settlement should be able to change even when the player is somewhere else.

I lead the design, project planning, quality strategy, Jira work management, and acceptance reviews under the **Spike N Surge** studio name, with collaborator input and a single inline AI coding agent helping implement and test the systems. We are building the underlying simulation first and leaving graphical gameplay until the text-based experience has been proven.

This is an active, long-term development project, **not a finished or released game**. It has real accepted simulation systems and executable QA evidence, but the complete human-playable text RPG is still a milestone ahead of us.

## At a glance

| Area | Status / evidence |
|---|---|
| Project | Original survival RPG, actively developed |
| Platform / code | Unity 6.3, C#, headless-first simulation |
| Automated tests | NUnit and Unity EditMode |
| Data and persistence | SQLite, migrations, save/restore and deterministic continuation |
| Work management | Jira Cloud for tickets, dependencies, and acceptance |
| Collaboration | ChatGPT-assisted design and review; one inline Codex coding agent |
| **Latest accepted full regression** | **8,057 / 8,057 passing Unity EditMode tests**, December 4, 2026 (ET); zero failures, skips or inconclusive cases |
| **Regression continuity** | **8,052 prior accepted test identities retained** |
| **Living-world sandbox** | Accepted; 100 NPCs, 3,600 in-game seconds, 50 completed crafts |
| **Independent NPC autonomy** | Accepted; 110/110 focused Unity tests and 9/9 renderer tests on merged main |
| **Readable simulation Chronicle** | 18 pages following 12 NPCs across 24 in-game hours |
| **Historical persistence regression** | **1,616 / 1,616 passing**, November 5 checkpoint; newer accepted save/restore and migration checks also passed |
| **Independent restore proof** | **91 worlds** at the November 5 checkpoint; subsequent independent writer/reader and historical restore checks verified |
| First playable text RPG | Integration and independent acceptance still pending |
| Continuous integration | Local automated acceptance evidence exists; GitHub Actions CI is **not** yet configured for the game |

*These are dated local verification results. Historical metrics, the accepted December baseline and sandbox evidence are distinct; none implies final playable-game acceptance or a live CI run.*

## What I do on the project

My involvement spans the **software development life cycle (SDLC)** and the **software testing life cycle (STLC)**. I turn ideas into scoped requirements, decide how features should fit existing systems, build the Jira roadmap, review implementation plans, define acceptance checks, interpret test evidence, and help coordinate fixes.

I use AI as a development partner, but it does not make the final product decisions. The coding agent can implement a design, run tests, and fix failures. I own the requirements, priorities, architecture decisions, quality expectations, and whether the result is acceptable.

One of the most useful lessons has been learning to ask: **What else could this change break?** A game with multiple interacting systems is an ideal place to make that question part of the daily workflow.

## QA and test strategy

| Practice | How I use it |
|---|---|
| **Requirements traceability** | Connect requirements and accepted design contracts to Jira issues, dependencies, and measurable acceptance criteria |
| **Regression testing** | Keep previously accepted behavior under test while adding new features, with focused and full Unity EditMode gates |
| **System integration testing** | Check that separate owners, including Health, Inventory, Work, Government, Decision, and Persistence, still interact correctly |
| **Boundary and negative tests** | Cover duplicate or invalid actions, stale authority, missing information, race conditions, rollback, migration faults, and corruption |
| **Save and restore testing** | Verify snapshots, SQLite versioning, historical compatibility, and continuation after a fresh process loads the world |
| **Deterministic replay** | Check that the same legitimate state and controlled randomness produce compatible results after restoration |
| **Defect investigation** | Preserve failing evidence, identify the actual owner of a defect, repair it, rerun focused cases, and then check broader regression |
| **Acceptance and release control** | Require exact-source test evidence, integration review, Jira closure, and branch cleanup after safe merging |

### What cross-system testing looks like

When an NPC chooses whether to seek office, a successful test means more than receiving a believable sentence. The person must have the right information, make an independent decision, obtain the right authorization from Government, and produce a valid result. That choice must not grant fake authority, accidentally alter unrelated systems, or change after the world is saved and restored.

Because this is a simulation, a bug can cross several system boundaries before anyone notices it. The QA process is built around catching those problems early and demonstrating that the repair did not create a new regression.

## Our AI + Jira + GitHub workflow

We designed a workflow that makes a one-person-led development effort manageable without treating speed as a substitute for quality.

1. **Define:** I set the feature goals, expected behavior, limitations, and questions that must be answered.
2. **Reconcile:** We compare the plan against the actual repository and neighboring systems, then challenge it through repeated fresh-eye reviews.
3. **Track:** Jira holds the work, dependencies, blockers, and acceptance obligations. GitHub holds source, review history, system contracts, and verification records.
4. **Implement:** One inline Codex agent works in an isolated feature workspace, following the agreed design and implementation plan.
5. **Test and repair:** We use source-backed preflight checks, focused tests, regression runs, and special persistence/replay gates as appropriate. Repairable failures are fixed and retested.
6. **Accept and integrate:** We verify the exact tested source, update documentation and Jira, integrate accepted work to `main`, and safely remove merged feature branches.

ChatGPT helps with architectural analysis, Jira reconciliation, reviews, and handoffs. The inline coding agent implements and verifies the plan. **I remain responsible for human decisions and QA acceptance.** It is a collaborative workflow, not a claim that one person manually authored every line of game code.

## Current QA checkpoint | December 5, 2026

### Regression growth and acceptance

| Recorded milestone | Passing Unity EditMode tests |
|---|---:|
| November 5: Decision and Autonomy V3 | 7,020 |
| December 2: accepted Work and persistence checkpoint | 7,930 |
| December 4: living-world sandbox | 8,052 |
| December 4 (ET): independent NPC autonomy | **8,057** |

The final unfiltered run passed **8,057/8,057**, preserving all **8,052** required predecessor test identities, with no failures, skips, inconclusive cases or duplicates. All 144 focused historical cases also passed. Fresh merged-main verification passed **110/110 focused Unity tests** and **9/9 Chronicle renderer tests**. The merged game tree and tested tooling are byte-identical to the full candidate run, so the accepted full-suite evidence carries forward. This is local automated acceptance evidence, not a new full CI run.

### Living-world sandbox and independent autonomy | accepted

The sandbox uses the same authoritative game systems intended for the RPG. It does not use a second NPC brain or script the outcomes being tested. Independent acceptance is separate from building the sandbox itself.

| QA area | Verified behavior or control |
|---|---|
| Autonomous decisions | Original NPCs form goals and choose actions; rested and fatigued characters can select different appropriate responses. |
| Social integration | Genuine question and reply, permitted information acquisition, witness reactions, relationship-driven later decisions, and faction joining or refusal. |
| Cooperative work | Genuine camp construction permission and resource use; refusal, deferral and missing build permission are negative controls. |
| Civic behavior | Named election scenarios with independently selected lawful civic choices. |
| Scale | A 100-NPC workload recorded 50 completed crafts in 3,600 game seconds. Independent acceptance compared productive 100-NPC tracks. |
| Bounded processing | The measured goal query examined the same number of rows in scenarios with 2 and 256 completed goals. |
| Persistence | Separate-process save and restore; merged-main Daylife and camp saves match uninterrupted controls byte for byte, and the productive 100-NPC save matches the accepted candidate. |
| Reporting | A readable 18-page Chronicle follows 12 NPCs across 24 game hours with source-linked observations. Authorized original speech is verified separately; private dialogue and reasoning are withheld from sanitized reports. |

These results establish the supported autonomy milestone. They do not establish an unrestricted emergent society or final human-playable game acceptance.

### Defect investigation in practice

Sandbox comparison exposed inconsistent crafting completion times when NPC simulation detail changed, even when output quantities matched. The original failure was preserved, the owning system corrected, and timing and interrupted learning retested. A later government restore validation defect was also corrected and verified. This illustrates why integration QA must compare actual state, timing, authorization and continuation rather than only visible outputs.

### Engineering workflow improvements

Major changes receive design, cross-system and implementation-plan reviews. ChatGPT supports controlling design and independent review; one inline Codex agent executes the approved plan, implements, tests and documents the evidence. I retain final acceptance authority. Safeguards require a material, reproducible concern before expanding scope, the smallest safe correction, and an explicit stopping point when the agreed gates pass.

## Historical verified milestone: Decision & Autonomy V3

The **November 5, 2026** accepted Decision V3 implementation is a concrete example of the process. It introduced independent NPC civic decisions and real Government handoffs while preserving earlier system behavior.

- **7,020 / 7,020** full Unity EditMode tests passed, with zero skips or inconclusive cases.
- **1,616 / 1,616** Persistence cases passed within that accepted test checkpoint.
- **91 worlds** passed independent writer/reader cold continuation checks, including database integrity and matching future outcomes.
- Actual regression failures were recorded and repaired, then all affected tests and the full suite were rerun.
- GitHub `main` integration, Jira Done status, and safe feature-branch cleanup were verified after acceptance.

These results are backed by internal test manifests and acceptance documentation. They reflect the specific approved source at that checkpoint, not a universal pass for every unfinished game feature.

## Tools and environment

| Function | Tools / practices |
|---|---|
| Simulation development | Unity 6.3, C# |
| Test automation | NUnit, Unity Test Framework / EditMode |
| Data verification | SQLite, snapshot and migration checks, cold-process restore testing |
| Project / test management | Jira Cloud, requirement and defect tracking, acceptance gates |
| Source control | Git, GitHub, feature branches, review, controlled integration |
| AI collaboration | ChatGPT-assisted architecture / QA planning and inline Codex implementation |
| Evidence | Test manifests, source hashes, failure and retest records, acceptance summaries |

## Next milestone and project limits

The next major goal is a real, independently usable **text-based RPG** where players and NPCs can interact with a persistent world through the implemented simulation. The living-world sandbox and independent NPC autonomy gates are complete. Room-anchored stationary storage is in progress; coherent starting populations and social history, integrated world assembly, and separate human-playable acceptance remain ahead. **SNSNG-73** is the integrated assembly gate, followed by **SNSNG-74** for independent human-playable acceptance. Graphical gameplay is planned later.

The game development repository is private. This public portfolio entry summarizes what I do, how the QA process works, and verified historical results **without publishing game source code or internal Jira material**.

## Why it matters for my QA career

Ark of Amerigo has let me practice quality work every day, from writing testable requirements to deciding whether a complex feature is safe to integrate. It pushes me to investigate failures carefully, communicate clearly, think about the entire product, and keep trustworthy regression evidence.

Those are the same habits I want to bring to a professional QA Analyst role.

---

[**Return to QA Portfolio**](../README.md) · Ark of Amerigo / Spike N Surge · In active development
