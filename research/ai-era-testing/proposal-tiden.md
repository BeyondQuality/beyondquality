# Direction 3: Preserving Human Intent with Tiden

Discussion: https://github.com/BeyondQuality/beyondquality/discussions/28

**Disclosure and evaluation commitment**: Vitaly Sharovatov works at Qase as a developer advocate and contributes to this research. Discussions here helped inform Qase's development of [Tiden](https://tiden.ai/). This paper sets out a Tiden workflow to test in the companion [Tiden evaluation plan](tiden-evaluation.md). We plan to publish evaluation methods, benchmarks, and results as the work progresses, including negative and inconclusive findings, and to release experiment code as open source where feasible. We invite critique, joint work, and reuse of this framework on other tools and processes.

---

## Context

The [analysis](analysis.md) identifies two debts that build up when coding agents write application code: comprehension debt (losing the "how") and intent debt (losing the "why"). Intent covers the business problem, the reasons behind choices, and the tradeoffs people consciously accepted. Without it, a team cannot tell whether working code should stay, change, or go. Because inspecting or testing agent output after the fact cannot recover lost intent ([evaluation](evaluation.md)), any answer to our [research question](analysis-research-question.md) must shape construction itself.

The [collaborative-building proposal](proposal.md) tests a synchronous answer: product, engineering, and QA steer one coding agent together in commit-sized steps. That setup runs into three practical limits:

- One QA engineer supporting five developers (the 5:1 ratio) cannot attend five live building sessions at once.
- Product knowledge and decision authority are often shared across parallel workstreams.
- Live three-role sessions carry calendar, timezone, and opportunity costs even when total delivery cost favours prevention.

Stepping away from live multi-role sessions gives up real-time discovery of unstated rules and edge cases as code emerges. It also foregoes dialogue-driven comprehension retention ([Shen & Tamkin, 2026](analysis-agents.md)) and gradual [cross-role T-shaping](proposal.md#secondary-effect-t-shaping-by-exposure) across product, engineering, and QA. Any asynchronous alternative has to offset those losses or show where they stay manageable.

This paper tests an asynchronous Direction 3 workflow built around [Tiden](https://tiden.ai/). Product, QA, and engineering contributors maintain shared specs and decisions on their own schedules while engineers run supervised agent sessions. The two proposals are not mutually exclusive. Synchronous collaborative building could also pair with Tiden to [capture and maintain session outputs as the system evolves and teams rotate](proposal.md#6-open-questions).

---

## Scope

This paper defines a testable hypothesis and its operating model; empirical tests sit in the companion [Tiden evaluation plan](tiden-evaluation.md). Five boundaries set its scope:

- **One concrete tool and process**: This paper examines one specific workflow where Tiden wraps an external coding agent. It does not cover spec-driven or asynchronous work in general.
- **Asynchronous team setting**: Engineers run separate agent sessions while sharing Product and QA support. Live multi-role building belongs to [collaborative building](proposal.md), and Section 5 compares both approaches alone and combined.
- **Limits on the two debts**: On intent, the workflow covers choices, reasons, and tradeoffs that people state or confirm. It cannot capture unspoken intuition or judge whether a business choice was wise. On comprehension, keeping line-by-line familiarity with generated code is out of scope by design. We ask only whether specs and session gates keep human understanding sufficient to *supervise*, *intervene*, and *evolve*.
- **Model capabilities held fixed**: Base LLM reliability and weight-level training (such as fine-tuning) stay out of scope. Both are treated as external variables ([research question](analysis-research-question.md)).
- **Behavioural testing on supported stacks**: Verification relies on spec-linked automated tests where test runners and reporters exist. It does not replace load testing, chaos engineering, or open-ended exploratory testing.

---

## 1. The core hypothesis

The hypothesis has two parts. First, Tiden's shared specs, decision records, pre-coding context injection, and session-close test gates keep stated human intent intact across sessions, edits, and team turnover. Second, supervising the coding agent through those specs and gates keeps human understanding sufficient without routine line-by-line code reading, at a lower net delivery cost.

Against our [research question](analysis-research-question.md), this targets the intent and lifecycle conditions directly. The workflow is designed to prevent intent debt for stated choices, anchor tests and docs in human input, and keep those anchors coherent as teams rotate. On comprehension, the research question notes that teams need less code familiarity when intent holds firm and agents are reliable. Today's unsupervised models, however, still produce plausible, subtly wrong code. Instead of assuming a better base model, this hypothesis bets on raising the reliability of the *supervised workflow* around the agent.

That bet has a clear boundary. Specs and functional tests check external product behaviour instead of internal code structure. Passing tests will not stop internal code structure from growing verbose and tangled across repeated autonomous edits (the SlopCodeBench pattern in [lifecycle drift](analysis-lifecycle.md)). Even when routine code reading drops, teams still need architectural understanding to *evolve* the system and code-level debugging to *intervene* when automated repair stalls.

Introducing Tiden into the workflow predicts four concrete outcomes:

- **Earlier decisions constrain new construction**. Feature prompts rarely repeat every past rule, so an agent can satisfy a new request while quietly breaking an old one. Injecting active specs and decisions before coding gives the agent both the requested change and the rules it must preserve.
- **Unverified or broken changes trigger in-session repair**. Session close blocks until automated tests pass across touched and neighbouring specs. Missing coverage and failed runs return straight to the agent for repair before hand-off.
- **Reasons and known unknowns survive turnover**. A later engineer or newcomer can read an active rule alongside its stated reason, rejected options, and accepted tradeoffs. They can also see when a reason was never recorded, long after the original authors leave.
- **Specialists coordinate asynchronously around one record**. Product, QA, and engineering contributors define rules, edge cases, and fixes without attending every coding session live. Each engineer's agent pulls in relevant rules and flags overlapping file edits across parallel sessions.

In practice, these outcomes depend on records capturing human choices without inventing reasons, retrieval surfacing the right rules before and during edits, and linked tests failing when code breaks a spec. Agents also have to fix real bugs instead of routing around gates through weak assertions or routine waivers. Section 2 details how one session runs, Section 4 weighs savings against costs, and the [evaluation plan](tiden-evaluation.md) tests each link.

---

## 2. The operating model

Physically, Tiden is neither its own coding agent nor a standalone pull-request review bot. It wraps an external coding agent (such as Claude Code, Codex, or Cursor) through a hosted service, a local CLI, agent skills, optional host hooks, and test reporters wired to Git and CI.

Tiden keeps two distinct product records ([specs documentation](https://docs.tiden.ai/docs/product/specs)). Editable Markdown **specs** describe observable product behaviour and carry **file anchors** (stored links to the repository files that implement them), provenance, and revision history. Separate atomic **decision records** store stated choices, quoted rationale, rejected options, and human-versus-agent provenance. A decision carries human provenance and quoted rationale only when a person stated both the choice and the reason. Agent-inferred choices are labelled agent-authored without invented rationale, and unstated business reasons stay blank as visible **known unknowns**.

Proposed updates to specs, decisions, and test links stage on a **Tiden intent branch** inside Tiden's store, separate from the Git branch and pull request. Verification also separates two gates: a **session-close gate** governs finishing the current session, while a **branch quality gate** checks branch readiness across coverage, test runs, freshness, component risk, and production issues.

### Who does what

| Participant | Responsibility |
|---|---|
| People with product or domain authority | Write or review specs, business rules, stated reasons, rejected options, and tradeoffs asynchronously (or state them during tasks). Answer novel policy questions and authorise policy changes. |
| People providing engineering and QA judgment | Add technical constraints, edge cases, component risk levels, and test expectations to shared specs and suites. Review Tiden intent branches, session hand-off reports, and test links. Step in for hard debugging or architectural choices. |
| Coding agent (following Tiden skills) | Logs stated choices and provenance, writes application and test code, links tests to specs, and records mid-session clarifications. At settlement, judges whether each touched spec stays accurate or needs updating, and submits constrained risk acceptances or neighbour test deferrals for open gaps. |
| Tiden (CLI and hosted service) | Stores canonical and branched specs, decision records, and test links. Builds the working contract from pre-edit text match and post-edit file anchors. Flags file overlaps across parallel sessions and untracked Git merges, runs advisory checks, ingests test runs, and enforces gates. |
| Test runners and reporters | Run automated test suites in the target environment and report case-level pass or fail results keyed by test signature to Tiden. |

These rows describe responsibilities rather than job titles or fixed headcount, and one person may hold multiple roles.

### Before implementation

Specialists can write or refine planned specs, acceptance criteria, risk rules, and decisions in Tiden before coding starts. An engineer can also state a new goal and its reasons when opening a session. Working asynchronously avoids three-person calendar alignment, though it brings a classic handoff tradeoff. Without live build-time dialogue, pre-written specs can be incomplete, ambiguous, or noisy ([agents analysis](analysis-agents.md), [industry-response evaluation](evaluation.md#direction-1-inspection)).

At session start, Tiden injects a **working contract** into the agent's context. Because no code diff exists yet, initial retrieval finds candidate specs by **text match** against the stated objective, plus any named planned specs. The contract pulls in active decisions on those specs, their anchored file paths, open test gaps from past sessions, and unfinished intent branches. It also flags Git commits merged outside Tiden and file overlaps with other open sessions or pull requests. Once the agent edits code and refreshes session state, Tiden switches from text match to **file anchors**. Scope then covers specs anchored to changed files, plus one-hop neighbour specs that share an anchored file or sit one level above or below in the spec tree.

On an existing (brownfield) codebase, Tiden can import requirements from issue trackers or docs, ingest supported test suites, or infer draft specs from code. Code inference only describes what the current code does; it cannot recover unrecorded business reasons. If legacy or prior AI-written code contains a bug, bulk or cursory human approval ratifies that bug into "human-confirmed" baseline intent. That reproduces the [generative ratification loop](analysis-lifecycle.md) during onboarding unless reviewers check inferred specs carefully against domain knowledge.

### During construction

The coding agent writes code and tests against its working contract. If scope shifts mid-task, it refreshes the contract so newly touched file anchors enter view. When the agent spots an ambiguity, it asks the person running the session, who can consult Product or QA colleagues. It then logs the answer as a human decision with quoted rationale and rejected options. Because language models lack tacit shared understanding ([agents analysis](analysis-agents.md)), the agent can still fill unspotted gaps silently.

When coding finishes, Tiden separates **hard session-close blocks** (which refuse completion and keep the session open) from **advisory checks** (which save findings on the session without blocking close):

1. **Hard session-close blocks**:
   - *Mandatory settlement*: Any session with a code diff must record a **settlement** listing spec updates, new specs, and decisions. Pure refactors, tooling edits, or test-only changes must state that product behaviour is unchanged.
   - *Judgment on touched specs*: Every spec anchored to an edited file requires an explicit call at settlement. The agent must update its prose, attach a decision or non-goal, or explain in one line why the text still holds. Risk acceptance cannot bypass an undecided touched spec.
   - *Passing tests on touched and neighbour specs*: Close blocks while any active spec on a changed file, created or edited in the session, or one hop away is unlinked, unrun, or failing. Clearing an open spec requires a **runner-reported passing test** or an explicit **risk acceptance** restricted to external blockers or quoted human scope limits, never effort or volume. For untouched one-hop neighbour specs with missing or unrun tests only, the agent may record a **test deferral** instead. Both risk acceptances and neighbour test deferrals remain flagged for human review.
2. **Advisory checks**:
   - *File-scope drift*: Tiden compares edited file paths against the anchored paths pulled at session start to record scope expansion or drift. It checks file paths rather than business logic and never blocks close.
   - *Current-session LLM decision check*: Tiden runs an LLM judge before settlement to compare the diff against decisions recorded *in the current session*. It skips when no new decisions were recorded and logs warnings without blocking close.
   - *Historical decisions in scope*: Earlier decision records on retrieved specs enter the working contract as read-only context with quoted reasons and rejected options. They do not trigger automated gate blocks.
   - *Branch quality gate*: Tiden reports **branch quality gate** verdicts (covering run freshness, component risk, and production issues) at session close. Blocked verdicts prompt follow-up without blocking session close itself.

When a hard block refuses close, Tiden returns the exact test gaps or undecided specs to the agent. The agent inspects the mismatch, fixes code or tests, re-runs the test reporter, and retries close within the same session. Runner execution results and gate rules replace unverified agent self-reports, though a [testing theatre](evaluation.md#direction-1-inspection) risk stays open. The coding agent still writes new test assertions, drafts risk-acceptance and deferral reasons, and judges whether touched spec prose still holds.

### Closing the session and starting the next

Settlement writes proposed spec updates, decision records, and test links to a **Tiden intent branch** rather than canonical main. It also links the Git pull request to that branch. Human review spans two separate surfaces ([intent capture](https://docs.tiden.ai/docs/how-to/configure-agents#set-up-intent-capture), [branches](https://docs.tiden.ai/docs/product/branches)). Tiden's intent-branch diff preview displays **spec-tree changes only**, whereas risk acceptances and neighbour test deferrals sit on the **session record and hand-off report**. Reviewers must check both surfaces to catch waived or deferred test gaps before merge.

Turn-to-turn continuity depends on the coding-agent host. **Claude Code and Codex** support lifecycle hooks (once the user approves hook trust in Codex). Those hooks surface unfinished sessions on prompts, stop agents from truncating Tiden CLI output, and warn before a turn ends with unverified work. Claude Code also restores the working contract after restarts or context compaction. Hosts without those hook APIs, including **Cursor, Gemini, and Copilot**, rely on skill prompts and passive session-end or post-commit capture. No host hook locks an engineer out of editing unrelated files; hard refusals fire only when CLI gate commands run. How reliably enforcement holds across hosts is tested in the [evaluation plan](tiden-evaluation.md#questions-for-the-experimental-program).

Merging a finished intent branch applies its proposed spec updates, decision records, and test links to canonical main. Updating a record, authorising a policy change, and passing tests remain distinct events whose interaction has to be tested empirically.

The operating cycle runs in six steps:

**Shared multi-role intent → working contract at start → coding and runner-backed gates → repair, deferral, or human decision → two-surface review → updated record for later work**.

---

## 3. From preserved intent to prevention and better appraisal

### Earlier intent shapes new construction

Consider an online shop whose product owner records a policy (adapting the refund case from the [research question](analysis-research-question.md)):

> Refunds above $500 require manager approval. We accept slower processing of large refunds because we want to limit refund abuse.

The team also logs a rejected option: requiring approval on every refund was rejected because support could not handle the volume. Nobody ever states why the threshold is $500 specifically instead of $400 or $600, so that reason stays blank.

Weeks later, an engineer asks a coding agent to add bulk refunds without mentioning the $500 rule. A batch holding a $100 refund and a $1,000 refund must still leave the $1,000 refund waiting for manager approval. Tiden pulls the refund approval spec and its decision record into the working contract before coding (or via file anchors once refund files change). The agent sees both the new bulk-refund goal and the $500 rule it must keep.

The recorded reason matters alongside the rule. Suppose the engineer notices that a customer could split a $1,200 refund into three $400 batch items. Reading the recorded abuse concern lets the engineer flag the loophole to the product owner. Their cumulative-limit decision and rationale then enter the shared record for future sessions. Supplying cross-feature intent before incompatible code is written is the workflow's main prevention step.

### Verification returns incompatible work for correction

Suppose the agent ignores the working contract and writes bulk-refund code that pays both $100 and $1,000 refunds automatically. Section 2's gate rules show what catches that bug and what misses it:

- **Advisory checks do not block close here**. Bulk refunds edit the expected refund files, so file-scope drift sees normal paths. Because the bulk-refund task recorded no new decision in this session, the current-session LLM decision check skips (and is advisory even when it runs). Meanwhile, the historical $500 decision record sits in the contract as read-only context.
- **Blocking session close here depends on touched and neighbour test gates**. Session close blocks if an existing test linked to the $500 spec fails on the shared refund path, or if any touched or one-hop neighbour spec lacks a reported passing run. Tiden then returns the failure or missing test to the agent for repair, alongside settlement review of touched specs.

Two engineering boundaries govern that test evidence ([Tests documentation](https://docs.tiden.ai/docs/product/tests), [reporting integrations](https://docs.tiden.ai/docs/integrations/overview#test-reporters)):

1. **Signature matching versus assertion quality**: Tiden's skills tell the agent to read test bodies before linking them to specs. Even so, gates verify runner pass status by test signature without inspecting assertion strength. A linked test that only submits $100 refunds, or asserts that $1,000 auto-pays, still reports green unless someone audits the test body.
2. **Test-runner and static-import coverage**: Automated gating depends on supported runners and static signature import. Native wrappers or reporters currently cover Go and JavaScript suites in Vitest and Playwright. Jest and unintegrated runners require a JSON report bridge. Ecosystems such as pytest, PHPUnit, XCTest, and C++ currently lack native reporters or static import rules.

Within the [Cost of Quality framework](evaluation.md#the-economic-argument-coq-and-direction-12), this makes the Tiden workflow a hybrid: injecting multi-role intent before coding acts as prevention, while gating session close on test runs embeds appraisal inside construction.

### Interrupting the generative ratification loop

When AI generates tests and docs from AI-written code, every artifact agrees with the code surface and ratifies bugs into apparent intent: the [generative ratification loop](analysis-lifecycle.md). As in the [collaborative-building proposal](proposal.md#from-tests-to-all-lifecycle-artifacts), breaking that loop requires anchoring downstream artifacts in human-confirmed intent instead of code surface. Tiden stores human-stated specs and decision records outside repository code to supply that external anchor.

Settlement updates touched spec prose when code changes. Keeping human decision records (with provenance and quoted reasons) separate from those specs stops routine edits from overwriting the recorded "why". Human review of intent-branch diffs and session reports before merge remains the main safeguard against ratifying a buggy edit into canonical specs ([evaluation plan](tiden-evaluation.md#unit-and-time-horizon)).

### Corrections, policy revisions, and newcomers

People can fix an inaccurate spec or authorise a policy change when business rules evolve. Revising a choice mid-session keeps the earlier wording as a rejected option under the new reason instead of erasing it. Across later sessions, an authorised policy revision writes a new decision record and updated spec prose on an intent branch while preserving spec revision history.

A newcomer benefits from both retained reasons and **preserved known unknowns**. When asked to speed up refunds, a newcomer reads the abuse tradeoff and the rejected approve-all option. They can either speed up processing within the $500 cap or ask the product owner to revisit that tradeoff directly. If someone asks why $500 was chosen over $400, the blank rationale lets the newcomer recognise an unrecorded reason instead of acting on a fabricated explanation.

### Mapping to the eight-factor framework

To match the [industry-response evaluation](evaluation.md#evaluation-framework), the table below uses the same `{Yes, Partially, No}` scale. Unlike the shipped tools scored there, each rating describes a **hypothesis under empirical test rather than an established result**:

| # | Factor | Addressed? |
|---|---|---|
| 1 | Code volume | **Partially** (candidate): context injection, file-anchor test gates, and in-session repair run at agent speed. Human review of intent-branch diffs, session reports, clarifications, and test links still scales with change volume, and skipping that review raises ratification risk. |
| 2 | Comprehension per line | **No** (by design): the workflow does not preserve line-by-line familiarity with generated code. Instead, it tests whether spec supervision suffices for routine work, and measures where stalled repairs or [internal code decay](analysis-lifecycle.md) force manual code reading. |
| 3 | Feedback loop | **Partially**: Tiden closes the in-session test-and-repair loop and persists specs, decisions, and production issues. It supplies structured recall and gates instead of consequence-grounded judgment updating ([agents analysis](analysis-agents.md#cant-we-just-patch-this-the-limits-of-current-compensation-mechanisms)), and human curation still runs at human speed. |
| 4 | Shared understanding | **Partially**: the workflow narrows spec gaps by sharing explicit multi-role specs and decisions asynchronously across sessions. The coding agent still lacks tacit shared understanding for unstated assumptions ([pre-AI baseline](analysis-pre-ai.md), [agents analysis](analysis-agents.md)). |
| 5 | Test independence | **Partially**: human specs and existing suites define *what* gets tested independently of new code. When one agent writes both feature code and new tests, they can share a misreading, and gates check test signatures rather than assertion strength. |
| 6 | Novel failure modes | **Partially**: session gates catch plausible, subtly wrong code when linked tests fail on recorded rules. Advisory LLM checks share model blind spots, and bugs in unspecified behaviour or weak assertions can still pass. |
| 7 | Business domain understanding | **Partially**: Tiden retains and injects stated domain rules, reasons, tradeoffs, rejected options, and component risk. Teams still rely on people for local risk calibration ([business domain understanding](analysis-pre-ai.md#business-domain-understanding)) and spotting novel business exceptions. |
| 8 | Intent preservation | **Partially** (primary target, under test): Tiden preserves *explicitly stated* choices, quoted reasons, rejected options, blank unknowns, and provenance across turnover, depending on agent classification accuracy and intent-branch merge behaviour. Tacit intent and already-lost historical reasons remain outside its reach. |

---

## 4. The economics argument

Agent-generated code arrives faster than people can inspect and test it after the fact, while flawed specs turn into wrong code at machine speed. Tiden's economic case weighs three proposed savings against four offsetting costs.

### Proposed saving mechanisms

- **Fewer wrong first builds**: Injecting cross-feature specs and decisions before coding can prevent plausible edits that break existing rules. That saves tokens and engineering hours otherwise spent rebuilding context, hunting avoidable regressions, and rewriting code.
- **Less repeated manual checking**: Product and QA specialists can record a rule, abuse reason, or edge case once instead of re-explaining and re-checking it on every pull request. Routine omissions return directly to the coding agent inside the session.
- **Less manual regression testing**: On stacks with native test reporters, automated gate runs and repair loops are meant to cut repetitive manual checks after code edits.

### Offsetting costs, failure risks, and scaling limits

- **Linear token and tool spend**: Every supervised session adds token spend across contract injection, refreshes, LLM checks, settlement, and repair retries. Commercial Tiden licensing adds a platform fee on top. **Cost transparency**: [Claude Code Review](evaluation.md#direction-1-inspection) charges a linear per-PR fee (the "trust tax"), and [JiTTests](evaluation.md#direction-2-ai-generated-tests) carries unpublished per-change inference spend. Tiden's fees and extra token spend grow linearly with task volume too. Benchmarks must publish full token, inference, and tool costs per task.
- **Curation effort**: Keeping the record trustworthy takes recurring human work: writing specs, answering clarifications, **reviewing both intent-branch diffs and session reports**, auditing test links, fixing brownfield specs, and maintaining JSON runner bridges. If teams skip that curation while agents pass gates with weak assertions or routine waivers, supervision degrades into [testing theatre](evaluation.md#direction-1-inspection).
- **Parallel collisions and CI flakiness**: Parallel solo sessions raise total change volume and cross-stream collisions ([agents analysis](analysis-agents.md#two-types-of-companies-now-with-agents)). File-overlap alerts and neighbour test gates are meant to catch part of that friction without live three-role meetings. Even so, real conflicts across streams remain slow to untangle when neither engineer knows the generated code well. Growing suites of agent-written tests also raise shared CI flakiness ([pre-AI baseline](analysis-pre-ai.md#proactive-qa-companies)).
- **Costly debugging when repairs stall**: Skipping line-by-line code reading saves time on routine work, yet makes manual debugging harder when bugs escape ([agents analysis](analysis-agents.md#the-economics-shift-boehms-curve-in-the-ai-era)). Stored specs and decisions may help the agent fix some escaped bugs itself, though agent debugging skill sits outside this study. When the agent gets stuck on a subtle fault, tracing unfamiliar AI-written code by hand is slow and costly. Whether upfront prevention saves more than stalled repairs and escaped bugs cost is an empirical question.

### Measuring the complete cost

Under the [Cost of Quality framework](evaluation.md#the-economic-argument-coq-and-direction-12), faster initial coding pays off only when total prevention, appraisal, internal rework, and external failure costs drop per verified change. Evaluation must sum all model tokens, inference spend, and Tiden fees alongside role-disaggregated human time and queue delays (Product, QA, and Engineering). That role breakdown covers spec writing, setup, two-surface review, test-link audits, and manual debugging.

---

## 5. Evaluation

Empirical testing must answer four linked questions. First, do stated human decisions, reasons, and blank known unknowns survive and guide later work? Second, how much drift is prevented upfront or caught by hard test gates and advisory warnings, versus missed or masked by weak assertions and waivers? Third, where does code-level comprehension debt force manual debugging or allow [internal code decay](analysis-lifecycle.md) across iterations? Fourth, do net outcomes justify the full multi-role operating cost?

The first controlled experiment isolates what Tiden adds by holding everything else equal. Two groups run the same tasks with the same coding agent, model, and Product and QA access. One group uses Tiden while the control group does not. To avoid a strawman test against undocumented chat, the control group records the exact same rules, reasons, and revisions in standard repository files (Markdown specs, ADRs, `CLAUDE.md`, and CI tests). That tests whether Tiden's context injection, file anchors, and session-close gates beat disciplined repository docs and CI alone.

To test staffing claims, a second study compares four setups: solo repo workflow, solo with Tiden, live [collaborative building](proposal.md), and collaborative building paired with Tiden. A targeted sub-comparison also tests enforcement across Claude Code, Codex, and hookless agent hosts. The companion [Tiden evaluation plan](tiden-evaluation.md) specifies the metrics, seeded probes, controls, scoring rubrics, and falsification criteria.

---

## 6. Open research questions

- **How much verification and repair can the supervised loop complete, and where do waivers or host limits weaken it**? Which bugs do agents prevent or fix on their own under Tiden's session gates? How often do false-green tests, risk acceptances, or test deferrals need human audit, and how much does enforcement drop on hookless hosts compared with Claude Code and Codex?
- **Where do specs and gates suffice, and where does comprehension debt still demand reading code**? Can engineers steer and extend a growing system mainly through specs and session gates? Where do stalled repairs, cross-module bugs, and [internal code decay](analysis-lifecycle.md) still force manual code reading and design fixes, and at what cost?
- **Does human intent stay authoritative through onboarding, intent-branch merges, parallel sessions, and turnover**? Across brownfield onboarding, branch reviews, and team rotation, does current human intent govern later work? When policies change mid-flight across parallel sessions, do open sessions pick up the change while unstated reasons stay blank?
- **When does asynchronous Tiden supervision beat or complement live collaborative building**? Teams must weigh Product, QA, and Engineering load (including the 5:1 QA ratio), full token and tool fees, parallel conflicts, and rework. Under complete Cost of Quality accounting, when does solo work with Tiden beat repo specs and ADRs or live [collaborative building](proposal.md), and when does pairing them work best?

---

← [Collaborative-building proposal](proposal.md) | Next: [Tiden evaluation plan](tiden-evaluation.md) →

See also: [Research question](analysis-research-question.md), [Industry-response evaluation](evaluation.md), [Research hub](analysis.md).
