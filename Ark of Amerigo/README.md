<p align="center">
  <img src="assets/ark-of-amerigo-hero.svg" alt="Official Ark of Amerigo banner with atmospheric ruins, mountains, a glowing sun, and teal project lettering" width="100%" />
</p>

<p align="center"><strong>SPIKE N SURGE · IN DEVELOPMENT · QA &amp; REGRESSION TESTING · AI-ASSISTED SDLC / STLC</strong></p>

# Ark of Amerigo | Building a Living World, Testing Every Step

## The project

Ark of Amerigo is an original survival role-playing game set in an alternate-history world after a collapse. The idea is to create a world where people have lives of their own. They can have goals, make friends, work, disagree and respond to changing circumstances without the player telling them what to do.

I lead project planning, design and quality assurance under Spike N Surge, with collaborator input and AI assistance. We're building and testing the simulation before adding graphics. The game is still in development.

## Results at a glance

| Area | What we have verified |
|---|---|
| Automated regression tests | **8,057 of 8,057 passed** on December 4, 2026 (ET). No failures, skips or inconclusive results. |
| Existing coverage | All 8,052 previously required tests still pass. |
| Independent NPC behavior | The living-world test environment and separate autonomy review are complete. |
| Larger simulation | 100 NPCs tested together; 50 crafting tasks completed in one hour of game time. |
| Final integration checks | 110 focused Unity tests and 9 report-generation tests passed after merging the accepted changes. |
| Simulation report | 18 pages following 12 NPCs over 24 hours of game time. |
| Project status | Full playable text-based game remains in development. |

The results are from recorded local automated test runs. They are not live continuous integration results or a claim that the entire game has been completed.

## The Person Model: how the systems connect

The Person Model is the architectural foundation of Ark of Amerigo. Rather than treating an NPC as a simple scripted character, we represent each person through connected systems that share the same persistent identity. Each system is responsible for its own part of the character or world, and the systems exchange information without creating competing versions of the same facts.

| System group | Role in the simulation |
|---|---|
| **Identity, body and needs** | Identity, Lifecycle, Genetics, Appearance and Physical Attributes describe who an NPC is and their physical makeup. Health tracks their condition, while Survival Needs tracks hunger, thirst and fatigue. These systems provide the context for what an NPC is physically able or motivated to do. |
| **Personality, perception and knowledge** | Traits, Mind, Relationships, Perception and Knowledge shape how NPCs experience the world. An NPC's values, emotions, relationships and the information they actually possess can influence their choices. NPCs should not automatically know everything the game knows. |
| **Goals and Decision** | Goals represent what an NPC is trying to accomplish. Decision evaluates available opportunities against those goals, needs, personal values, knowledge and capabilities. It chooses an action, but does not invent the resources, permission or outcome needed to carry it out. |
| **Action and communication** | Movement, Work, Skills, Inventory, Combat and other world systems determine what actually happens. Semantic Interaction defines the meaning of a social action, Perception checks whether it was received, and Language turns supported, committed exchanges into dialogue. Wording does not create new facts or make decisions. |
| **Society and lasting consequences** | Factions, Government, Settlement and other shared world systems provide the social and physical context for NPC actions. Outcomes can influence an NPC's knowledge, emotions, relationships and future goals. Save and restore testing checks that these connected states remain consistent over time. |

A useful way to understand the flow:

**Needs, Mind, Perception and Knowledge → Goals → Decision → Action → Consequences → Future decisions**

Imagine an NPC who wants shelter. Their needs and goals may motivate them to look for a campsite. Perception and Knowledge determine what they actually know about the area; Decision chooses an available action. Movement brings them to a site, and Work, Inventory and Construction determine whether a campfire can actually be built. An invitation to help must be accepted independently, and permission and resources must be available. The outcome can then influence later goals or relationships. This illustrates the system connections; the accepted sandbox includes real camp construction, consent and refusal, resource use, and separate relationship-driven decision tests.

This is the approved architectural direction, not a claim that every planned capability is implemented. The supported autonomy scenarios have passed acceptance; additional society and gameplay features are still being developed.

## My role

I manage the project from the initial idea through design, development, testing and approval. I define what a feature should do, decide what needs to be tested, organize tasks in Jira and review the evidence before approving changes.

ChatGPT helps me plan designs and challenge assumptions. A single Codex coding agent helps implement changes, run tests and address defects. I make the final decisions about priorities, requirements and quality. This is a collaborative approach, not a claim that I personally wrote every line of code.

## How I approach quality assurance

| QA practice | What it means in this project |
|---|---|
| Requirements and traceability | Every feature has clear expectations and tracked work in Jira. |
| Test design | I consider what should happen in ordinary situations, at the limits of a feature and when something goes wrong. |
| Regression testing | We check that changes do not break features that previously worked. |
| Integration testing | We check how features work together, not just in isolation. |
| Defect investigation | We reproduce issues, preserve the failed results, find the cause and retest the fix. |
| Data and save testing | We verify that saving, reopening and continuing the world does not lose or change information unexpectedly. |
| Acceptance | I review the evidence and approve only the work that meets the agreed expectations. |

### How I test the connections

**Requirements and traceability.** I define what each system is responsible for, document expected behavior and map it to Jira tasks and acceptance criteria. I review how a proposed change affects neighboring systems before implementation begins.

**Integration and end-to-end testing.** I design scenarios that follow an action from an NPC's motivation through the decision, actual execution and resulting state changes. I check more than the final output: the cause, permissions, timing and effects must also be correct.

**Negative and boundary testing.** I test missing resources, refused requests, unavailable information, invalid commands and interrupted activities. A feature must fail safely when conditions are not met. For example, an NPC must not gain information from a conversation they could not hear.

**Regression and defect investigation.** I preserve failing results, investigate which system is responsible, review the proposed fix and require targeted retesting followed by the broader automated regression. I compare individual test identities, not just the total, so earlier coverage cannot silently disappear.

**Data integrity, scale and acceptance.** I require save and restore comparisons, tests across active and distant simulation levels, and measured larger population scenarios. I review the results against the agreed criteria before approving changes and updating Jira and GitHub.

### A real example of finding a defect

We discovered that NPCs could finish the same crafting task at different times depending on how closely the game was tracking them. Both produced the correct item, but the difference in timing affected other parts of the simulation. A test that only checked the final inventory would have missed it.

We preserved the failing test, corrected the underlying problem and verified that the repair did not break earlier work. A separate issue involving government activity after reopening a saved world was also corrected and tested. These are examples of why I look beyond the most obvious result when testing software.

## What the simulation has proven

We completed the living-world test environment and a separate independent review of NPC behavior. The scenarios use the actual game systems rather than scripting the outcomes we want to see.

| Area tested | What happened |
|---|---|
| Independent choices | NPCs formed goals and chose actions based on their circumstances. Rested and tired characters could make different decisions. |
| Conversations and relationships | NPCs asked questions, replied, learned information and made later choices influenced by earlier help. |
| Cooperation and boundaries | NPCs worked together to build a camp, but could refuse or defer. Work without the necessary permission did not succeed. |
| Community decisions | NPCs joined or refused groups and participated in an election using the game's rules. |
| Scale | A 100-NPC simulation completed 50 crafting tasks in one game hour. In another test, increasing the number of completed goals from 2 to 256 did not increase the number of records the software needed to examine. |
| Saving and reopening | Separate processes saved and reopened the world. The resulting save files matched the uninterrupted day-to-day and camp runs exactly; the 100-NPC save also matched the accepted version. |
| Reporting | The 18-page Chronicle describes the lives of 12 NPCs in chronological order and links observations to recorded evidence. Private thoughts and dialogue remain outside the shared report. |

These scenarios establish the supported NPC behavior milestone. They do not prove every possible social behavior or that the complete game is ready for release.

## How the automated tests have grown

| Milestone | Passing tests |
|---|---:|
| November 5: character decisions and civic behavior | 7,020 |
| December 2: work and save reliability | 7,930 |
| December 4: living-world test environment | 8,052 |
| December 4 (ET): independent NPC behavior review | **8,057** |

The latest full Unity EditMode regression run passed all 8,057 tests with no failures, skips, inconclusive cases or duplicate test identities. All 8,052 required earlier tests were retained. Another 144 focused historical cases passed.

After merging the approved changes, we ran 110 focused Unity tests and nine report-generation tests successfully. The game code and testing tools matched the version that passed the full suite, so the full result remains valid for that accepted version. Separate-process save tests also matched the earlier accepted results.

An earlier November checkpoint included 1,616 passing persistence tests and 91 independent world save and restore proofs. Newer save testing covers interrupted work, compatibility with older saves and recovery from failed saves.

## How we organize the work

1. I define the feature, its requirements and what will count as success.
2. We review the design and consider risks before writing code.
3. Jira tracks the tasks, dependencies, blockers and progress. GitHub records changes and review history.
4. Codex implements the approved plan and runs tests.
5. We investigate failures, verify corrections and check existing features for regressions.
6. I review the evidence before approving the work. We merge accepted changes and update the documentation and Jira.

We also avoid adding complexity just because it is technically possible. A change should solve a real problem, and the solution should be no more complicated than necessary.

## Tools and technologies

| Tool | How we use it |
|---|---|
| Unity 6.3 and C# | Build the simulation and game systems. |
| NUnit and Unity Test Framework | Run automated tests and regression checks. |
| SQLite | Store game data and test save integrity, older save compatibility and recovery. |
| Jira Cloud | Manage requirements, tasks, defects and acceptance criteria. |
| Git and GitHub | Track changes, reviews and evidence. |
| ChatGPT and Codex | Assist design, review, implementation and testing under human direction. |

## Where the project goes next

Independent NPC behavior has passed its milestone review. As of December 5, 2026, work includes storage inside buildings, with starting populations and social history still ahead. The next major goal is a playable text-based RPG that brings the systems together, followed by a separate final acceptance review before graphics.

The game repository and detailed internal test records are private. This public case study explains the work and verified results without exposing the source code.

## Why this matters for my QA career

This project gives me practical experience taking complex ideas and turning them into clear, testable requirements. It has taught me how to investigate defects that are not immediately obvious, communicate results, manage competing priorities and make decisions based on evidence instead of assumptions. Those are the habits I want to bring to a professional QA Analyst role.

---

[**Return to QA Portfolio**](../README.md) · Ark of Amerigo / Spike N Surge · In active development
