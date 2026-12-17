# Agentic Conformance (Assurance) System — consolidated design, revision 2

This document matches the 49-page architecture deck and the contract file. It replaces the first-edition text. For a short version, read `Agentic_Conformance_In_Plain_English.md` first.

This is a design. Nothing here is built or measured. Numbers in examples are illustrative. Exact AWS services, API schemas, targets and versioning are still proposals.

## 1. Summary

Build one conformance service. The authoring workflow calls it through an API. The service checks that what was produced (E) still matches what was approved (I). It reports a **conformance decision**: PASS, FAIL or INCOMPLETE, with findings and evidence.

The service does not decide what happens next. Authoring decides to advance, repair or hold. Delivery decides to keep or roll back a deployment. Operations decides the response to a finding in production.

The service checks at five stages: design time, code, the CI run, the first minutes of live traffic after a deployment, and every real decision after that.

Inside the service, fixed code decides everything that has an exact answer. Eight generic AI agents gather evidence, judge meaning, try to break the candidate and explain findings. Fixed rules turn their output into one decision. A test that ran outranks an opinion.

The agents are generic. A **conformance profile**, one per use case, gives them the knowledge, context, rules, checks and proof for that use case.

The service gives evidence-backed confidence inside a stated scope. It does not prove that every possible behavior is correct. It does not show that an approved requirement was a good business decision.

## 2. Conformance and assurance

Conformance asks one question: does the candidate's structure, meaning and observed behavior meet the approved obligations?

Assurance is the confidence that the answer deserves. It comes from the checks plus proof that the agents are reliable, complete evidence, provenance, human adjudication and observations in production.

Provenance says which inputs, tools, configurations and people produced a result. It does not make the result correct.

In I=E terms, I is approved intent and E is the implementation and its execution evidence. The result is a bounded judgment backed by evidence. It is not a mathematical proof that arbitrary Java equals every reading of a natural-language requirement.

| Design decision | Agreed position |
|---|---|
| Delivery | One central hosted service, behind an API. Only the fixed rule evaluator can run on a tenant's side. |
| Caller | The agentic authoring workflow, and the delivery workflow after a deployment. |
| What it returns | A conformance decision (PASS, FAIL, INCOMPLETE), findings, evidence and a binding. Never a gate decision. |
| Gates | Gates belong to authoring. A gate calls a named check set. |
| Stages | Design time, code, CI run, deployment window, post-execution. |
| Agents | Eight generic agents, owned by the platform, the same for every tenant. Four are on the authoring path and are built first. |
| Who decides a check | Fixed code for structural, evidence and rule checks. Executed tests for behavior. Judges only where meaning must be interpreted. |
| Configuration | A conformance profile per use case: knowledge, context, rules, checks, proof, with a marked policy section. |
| Pilot | The conformance team writes the first profile and pilots it with the authoring team. Tenants write their own later. |
| Advisory mode | A check set is advisory until three conditions hold (section 5). |
| Human participation | People resolve UNKNOWNs and correct findings inside the service. Exceptions belong to authoring. |
| Context and knowledge | Registered connectors fetch what is being checked. A knowledge base with keyword and vector search serves domain knowledge. |
| Production | The service checks in production and reports. It does not pause, roll back or change a release. |
| Signals | Anomaly and outcome drift, change-risk forecast, agent accuracy trend and decision-mix trend are target state, built later. |
| Deferred | Tenant-designed orchestration, detailed SemVer and release manifests, arbitrary Java-to-behavior reconstruction, automatic production changes, blockchain provenance. |

## 3. The decisioning platform

| Platform element | Meaning for conformance |
|---|---|
| Control-plane UI | Shows artifacts, conformance results, review tasks, delivery progress and runtime findings. It is a display and an input surface, not an authority. |
| Agentic Authoring System | Cloud-hosted adaptation of the OpenSpec SDD process. It generates candidates, owns the gates, acts on each conformance decision and owns repair. |
| Graphite | Spring Boot framework for just-in-time DAG decisions. Domain adapters inspect supported graph definitions and Java node bindings. |
| Workflow | Long-running AWS Step Functions process, expressed through the platform's Java workflow SDK and synthesized during delivery. |
| Rules and DMN | Java-expressed rules, an embedded engine and the applicable decision model. A DMN artifact is not mandatory for every use case. |
| BPMN | The business-flow contract. It may compose several workflows and graphs. It does not hold every node's business logic. |
| ct-graphite | GitHub monorepo for framework SDKs, tenant modules, Java implementations and SDD artifacts. |
| Tenant deployment repository | Resolves framework and tenant libraries, assembles them, produces the behavior manifest and starts the deployment pipeline. |
| OnePipeline, BogieFile, CDK | Jenkins delivery and its configuration, with CDK synthesis and deployment. |
| Artifactory | Source of published build artifacts. Publication is not production authorization. |
| 7PS | The existing automated test environment. It supplies behavioral evidence tied to a candidate. |
| Exchange | Service discovery and API gateway. Conformance does not sit in the path of each decision request. |

The service is independent of the authoring system's agent SDK and model provider. No agent framework or model family is chosen here. Models and agent configurations are qualified together, for a stated scope.

## 4. The five stages

| Stage | Started by | Check set | Intent (I) | Evidence (E) | Checks | Agents |
|---|---|---|---|---|---|---|
| 1. Design time | Gate G1 | `prd-to-spec` | Approved PRD | Spec | Structural, semantic | Evidence investigator, intent judge |
| 1. Design time | Gate G2 | `spec-to-model` | Accepted spec | Process model (BPMN, DMN), invariant definitions | Structural, semantic | Evidence investigator, intent judge |
| 2. Code | Gate G3 | `spec-to-code` | Accepted spec and process model | Generated Java and its unit tests | Structural, semantic, behavioral on unit tests | All four on the authoring path |
| 3. CI run | Gate G4 | `candidate-to-intent` | Approved intent | Assembled candidate and its CI test results | Behavioral, evidence | Evidence judge, counterexample agent |
| 4. Deployment window | Delivery, after a deployment | `deployment-to-intent` | Approved intent for that deployment | Live traffic in the first 5 minutes | Version, path, rule-based invariants | Incident investigator on a failure |
| 5. Post-execution | Each completed execution | `execution-to-intent` | Approved intent for that deployment | Each real decision, on real data | Version, path, invariants | Runtime judge; incident investigator on a failure |

Check set names are illustrative. Authoring can add, rename or reorder its gates without a change to the conformance API. The design covers all five stages. Which check set is built first is agreed with the authoring team.

**What authoring, delivery and operations own.** The gates. When to call conformance. What to do with each decision: advance, repair, hold, roll back or pause. Exceptions. The repair loop and its attempt limit.

**What conformance owns.** The check sets, defined in the profile. The agents and checks behind them. The decision and its evidence, at every stage, production included. Whether a decision is still advisory.

The end-to-end path is: UI → authoring with gates G1 to G3 → ct-graphite branch and PR → existing approval and merge → library OnePipeline → Artifactory → Renovate → tenant deployment repository → assembly, CDK synthesis and behavior manifest → CI and 7PS tests → gate G4 → deployment → deployment window → post-execution checks.

```mermaid
flowchart TD
    UI["Control-plane UI"] --> PRD["Clarify and approve PRD"]
    subgraph AUTHOR["Agentic authoring (owns the gates)"]
        PRD --> SPEC["Create spec; gate G1 calls prd-to-spec"]
        SPEC --> MODEL["Process model and invariants; gate G2 calls spec-to-model"]
        MODEL --> PLAN["Design, plan and tasks"]
        PLAN --> CODE["Java and tests; gate G3 calls spec-to-code"]
        CODE --> VERIFY["Verify, archive and open PR"]
    end
    VERIFY --> REVIEW["Existing PR review and merge"]
    REVIEW --> PUB["Library pipeline and Artifactory"]
    PUB --> BOT["Renovate and tenant deployment repository"]
    BOT --> TEST["Assemble, build behavior manifest, run CI and 7PS"]
    TEST --> G4["Gate G4 calls candidate-to-intent"]
    G4 --> DEPLOY["OnePipeline deploys on a current PASS"]
    DEPLOY --> WIN["Stage 4: deployment window, first 5 minutes"]
    WIN --> POST["Stage 5: every completed execution"]
    POST --> OPS["Findings reported; operations decides"]
    OPS -->|"Confirmed defect or new requirement"| PRD
```

Rules for the authoring path:

- On FAIL, authoring repairs and submits a new candidate. The checks for the affected requirements rerun.
- On INCOMPLETE, authoring holds the transition. A person resolves the UNKNOWN.
- If a later step changes something already assessed, the earlier result no longer applies. Authoring asks for a new assessment.
- An identical candidate, context snapshot and configuration returns the stored result. It is not run again.
- A model that legitimately does not apply is recorded as NOT_APPLICABLE with a reason. Nothing is invented to fill the gap. A required model that is missing is incomplete evidence.
- Publishing a library, or Renovate finding it, does not authorize production.
- G3 uses the node, unit and contract evidence available before merge. G4 adds evidence from the assembled candidate.

### The behavior manifest

A decision can change without a code change. A rule edit, a feature flag or a configuration value can do it.

The behavior manifest lists every version that affects behavior: framework and tenant library versions, rule-set versions, allowed flag states, configuration and reference-data versions. One digest covers all of them.

| Kind of change | What happens |
|---|---|
| Code or library | Full G4 assessment on the new manifest. |
| Framework library update for many tenants | Shared framework evidence is reused. Tenant-specific checks rerun in batches. |
| Rule set, configuration or reference data | A new manifest. Checks for the affected requirements rerun. |
| Flag state already assessed | No new assessment. The manifest lists the allowed states. |
| Flag state never assessed | A new assessment before the state is used. |

The G4 result records the digest. Delivery compares it with what is being deployed. Every execution event carries the digest in effect. An execution whose digest has no current PASS fails as an unapproved behavior version.

This control only works if the owners of rules, flags and configuration give each of them a version.

## 5. The conformance profile

The agents are generic. A generic agent is like a capable engineer on the first day at a bank. The skill is there. The knowledge of this bank is not. The profile supplies it.

There is one profile per use case. It has five sections.

| Section | What it holds |
|---|---|
| 1. Knowledge | Pointers to approved domain material: glossary, domain rules, regulations, ADRs, platform contracts. The material lives in approved sources, not in the profile. |
| 2. Context | Where the artifacts being checked are, and which is intent and which is implementation. Each source names a registered connector and a location inside it. |
| 3. Rules | The requirement catalog and the invariants. These are business intent. |
| 4. Checks | The named check sets. For each check: its method, its judges, its rubric and how evidence is gathered. |
| 5. Proof | Labeled cases and error targets that show the agents are right for this use case. |

### The policy section

Some settings can change a decision. They need an accountable approver. The test is one question: if this setting changed, could the same candidate get a different decision?

| Setting | Kind |
|---|---|
| Which checks are mandatory | Policy |
| The rubric: what evidence counts as a pass | Policy |
| How findings become PASS, FAIL or INCOMPLETE | Policy |
| Which sources count as approved | Policy |
| Who may resolve an UNKNOWN or correct a finding | Policy |
| The error target the agents must meet | Policy |
| Where the repository and documents are | Configuration |
| Which connector to use | Configuration |
| An agent's step and time limits, inside platform limits | Configuration |
| Pointers to the glossary and domain documents | Knowledge |
| The labeled cases themselves | Data |
| Invariants, such as "a score of 75 or more goes to manual review" | Business intent |

An invariant is a rule about the product. A policy is a rule about how conformance judges the product.

Platform limits always apply. A profile can be stricter than the platform. It cannot be weaker. A candidate file, a prompt or an agent cannot change a profile, review authority or tool permissions.

### Pilot first, self-serve later

| Topic | Pilot | Self-serve stage |
|---|---|---|
| Who writes the profile | The conformance team | Each tenant, within platform limits |
| Who approves the policy section | The conformance team while decisions are advisory. A domain owner and the authoring team before decisions are acted on automatically. | The tenant's accountable owner, checked by an independent validator |
| Who labels the proof cases | The conformance team builds the cases, including planted defects. Authoring engineers and a domain owner label them, two people per case. | Tenants, under the same two-labeler rule |
| Agents | The four on the authoring path | All eight |
| Check sets | The first one is agreed with the authoring team | The complete workflow |
| Orchestration | A fixed pattern: gather evidence, judge in parallel, reconcile | To be decided: the fixed pattern, or flows designed by tenants |
| Signals | Collect the data | Anomaly, drift, forecast and trend signals |

### Leaving advisory mode

An advisory decision needs a person to confirm it. A check set stops being advisory when all three hold:

1. **Proven on labeled cases.** The agents meet the agreed error target for this check set.
2. **Policy approved.** A domain owner and the authoring team approve the policy section.
3. **Trial on real changes.** People check its decisions on real requests, and agreement meets a target.

Qualification and advisory state are records the service owns. Storing a profile does not change them.

## 6. Proving the agents: qualification

Keep four things separate. A business rule such as `score >= 75` defines expected behavior. A rubric defines how evidence is judged. A result rule turns findings into a decision. A benchmark result measures whether one agent configuration is good enough. An average benchmark score cannot redefine correct business behavior.

```mermaid
flowchart TD
    T["Profile, rubrics and labeled cases"] --> V["Validate profile and cases"]
    V --> C["Calibrate on development cases"]
    C --> Q["Qualify on held-out cases, by slice"]
    Q --> R{"Meets the error targets?"}
    R -->|"No"| C
    R -->|"Yes"| A["Policy approval and a trial on real changes"]
    A --> P["Check set leaves advisory mode"]
    L["Live candidate and check set"] --> E["Context, checks and agents"]
    P --> E
    E --> D["Findings, human adjudication, conformance decision"]
    D --> F["Audit and incident review"]
    F -->|"Confirmed misses become new cases"| V
```

Rules for qualification:

- **Run the real thing.** Use the real retrieval, tools, agents, judges, reconciliation and result rules. Score each agent's steps as well as its output. Testing isolated prompts misses integration failures.
- **Keep labels sealed.** Held-out answers are never visible to agents, retrieval, shared memory or authoring. An offline scorer reads them after the run.
- **Protect the holdout.** Split related cases and near-duplicates together. Record each use. Add new labeled cases each period.
- **Two labelers.** Two people label each case independently. Agreement is measured. A suite below the minimum agreement cannot be used.
- **Where cases come from.** A shared starter suite for the domain. Planted defects: known errors put into conforming candidates. Tenant cases for tenant-specific rules.
- **Qualified slices.** A configuration is qualified for named requirement and defect types, such as threshold boundaries or data mapping. A check outside its slices returns UNKNOWN.
- **State targets as bounds.** Zero errors in 80 cases still allows a true rate of up to about 3.7% at 95% confidence. The target is stated as that bound, with a sample size.
- **Do not lower the bar to fit the result.** A miss means improve the configuration, narrow the scope or stay advisory.
- **Requalify on change.** A change to a model, prompt, rubric, adapter, context strategy or scope triggers requalification for what it affects. A successor configuration is qualified before a model version retires.
- **Machine and human separately.** Measure the machine alone, and the machine with human adjudication. Human corrections must not hide an unreliable evaluator.

Live candidates have no expert label. Do not claim live accuracy from unlabeled traffic. Section 17 covers how accuracy is watched after go-live.

### Metrics

Candidate metrics describe one submitted candidate. Benchmark metrics compare the service's judgments with approved labels on known cases. Keep them apart. Neither a benchmark score nor judge agreement is the probability that the current candidate is correct.

| Benchmark metric | Definition | Purpose |
|---|---|---|
| False acceptance | Known defective cases judged PASS / all known defective cases | The unsafe error. Stated as an upper bound with a sample size. |
| Defect detection | Known defective cases judged FAIL / all known defective cases | UNKNOWN is not a detected FAIL. |
| False rejection | Known conforming cases judged FAIL / all known conforming cases | Unnecessary blocking. |
| Decidable-case resolution | Decidable cases resolved to PASS or FAIL / decidable cases | Stops an always-UNKNOWN evaluator from looking safe. |
| Appropriate abstention | Ambiguous or incomplete cases judged UNKNOWN / such cases | These UNKNOWNs are correct. |
| Retrieval recall | Share of labeled deciding evidence that the context bundle contained, per check | All judges read the same bundle, so its completeness is measured. |
| Label agreement | Agreement between the two labelers, per suite | Checks the labels themselves. |
| Evidence accuracy | Correct, supported findings / findings emitted | Catches a lucky verdict with wrong reasons. |
| Repeatability | Verdict changes across repeated runs of the same case | Measures instability. |
| Cost and time | Cost per case, p50 and p95 latency, human workload | Sets usable operating limits. |

Illustrative G3 result:

| Expert label | PASS | FAIL | UNKNOWN |
|---|---:|---:|---:|
| 80 conforming cases | 78 | 0 | 2 |
| 80 defective cases | 0 | 78 | 2 |
| 40 ambiguous or incomplete cases | 0 | 0 | 40 |

False acceptance is 0/80, with an upper bound of about 3.7% at 95% confidence. Defect detection is 78/80 = 97.5%. False rejection is 0/80. Decidable-case resolution is 156/160 = 97.5%. Forty UNKNOWNs are correct. Four are unexpected.

Report case counts and uncertainty with every number. Slice by check set, rule type, severity and artifact type. A pooled average dominated by easy cases must not qualify a hard slice.

## 7. Inside the service

```mermaid
flowchart TD
    A["Authoring or delivery workflow"] --> B["Assessment API"]
    U["Control-plane UI"] <--> H
    subgraph C["Agentic conformance service"]
        B --> O["Conformance workflow (orchestrator)"]
        O --> P["Context resolver (fixed code)"]
        P --> S["Structural checks and rule evaluator (fixed code)"]
        P --> EI["Evidence investigator"]
        EI --> EB["Shared evidence board"]
        S --> EB
        EB --> J1["Intent judge"]
        EB --> J2["Counterexample agent"]
        EB --> J3["Evidence judge"]
        J2 <--> X["Isolated executor"]
        J1 --> R["Reconciliation (fixed rules)"]
        J2 --> R
        J3 --> R
        S --> R
        R --> D["Result rules: PASS, FAIL or INCOMPLETE"]
        R --> H["Human adjudication"]
        H --> D
        D --> REC["Result, binding and evidence records"]
    end
    REC --> A
```

The diagram shows logical responsibilities, not separate microservices.

| Component | Responsibility | Boundary |
|---|---|---|
| Assessment API | Authenticate the caller. Accept the request. Return an ID and a status location. | Asynchronous. No connection is held open while people review. |
| Conformance workflow | Start each check and each agent. Pass results between them. Enforce limits. Record every step. | Mandatory steps are fixed by the profile. An agent cannot skip one. |
| Context resolver | Fetch the exact versions through registered connectors. Check approval. Take a snapshot. Build a per-check bundle with a completeness record. | Fixed code. It is not an agent. |
| Structural checks | Parse, extract, normalize and compare. | Fixed code. No judge. |
| Rule evaluator | Evaluate rule-based invariants over recorded facts. | Fixed code. The only part that can run on a tenant's side. |
| Agents | Gather evidence, judge meaning, find counterexamples, explain findings. | Structured output only. No agent writes to a store or calls another agent. |
| Isolated executor | Run one proposed case against the candidate. | A tool. It holds no credentials. |
| Shared evidence board | Hold validated observations for one assessment. | Agents read it. Only the workflow writes to it. Peer conclusions are never on it. |
| Reconciliation | Turn judge conclusions and executed evidence into one verdict per criterion. | Fixed rules, not a prompt. |
| Result rules | Turn findings into PASS, FAIL or INCOMPLETE. | Fixed rules from the policy section. |
| Human adjudication | Resolve UNKNOWNs and correct findings. | Tasks belong to the service. The UI is the surface. |
| Qualification harness | Run the real configuration against labeled suites. | Sealed labels are read by the offline scorer only. |
| Evidence and audit store | Keep sources, tool outputs, findings, human actions and result history. | Corrections supersede. Nothing is erased. |

Keep records, scheduling, adjudication and result rules domain-neutral. Decisioning-specific checks come through adapters for Graphite, workflows, rules, BPMN/DMN, Java annotations and CI evidence. A new domain needs its own contracts, checks and labeled cases.

## 8. The eight agents

The agents are owned by the platform. They are the same for every tenant. A profile configures what they work with. It cannot change an agent. A profile can lower a limit; it cannot change a loop.

| Agent | Job | Started by | Its loop | Stops when | Returns |
|---|---|---|---|---|---|
| Evidence investigator | Finds the evidence a judged check needs | Conformance workflow, when a check rule asks for agent-gathered evidence | Plan a search, read with a tool, record an observation, check what is missing | It has enough evidence, or reaches the step limit | Observations with source references, and what it could not find |
| Intent judge | Checks the approved obligation is preserved | Conformance workflow, on a judged semantic check | Read the context, assess each criterion, ask for more evidence, reassess | Every criterion has a verdict, or the step limit | PASS, FAIL or UNKNOWN per criterion, with cited evidence |
| Counterexample agent | Looks for an input that breaks the requirement | Conformance workflow, on a judged check that lists it | Propose a case, run it in the isolated executor, read the result, refine | A case is reproduced, or N tries are used | A reproduced case, or none |
| Evidence judge | Checks the tests really assert the requirement | Conformance workflow, when a behavioral check has test results | For each test, read its assertions and result, and rate it | Every test is rated | How strong each test is as evidence |
| Runtime judge | Judges invariants that are not rules | Runtime path, after an execution completes, as policy sets | One call per judged invariant | After that call | PASS, FAIL or UNKNOWN for that execution |
| Incident investigator | Traces a runtime violation to its cause | Runtime path, on a FAIL or a signal | Pull the trace and version differences, form a likely cause, test it on other executions | A cause is supported, or the step limit | Likely cause, affected executions, a suggested response for operations |
| Review assistant | Answers a reviewer's questions | A person | Retrieve stored findings and evidence, answer with references | The question is answered | An answer with evidence references |
| Case builder | Plants defects to make benchmark cases, offline | Qualification harness | Take a correct candidate, plant one defect, output it for labeling | The batch is complete | Defective variants for people to label |

The first four are on the authoring path and are built first.

Rules for every agent:

- Agents never call each other. A request for more evidence goes through the workflow.
- Judges on the same check run in parallel. They do not see each other's conclusions before reconciliation.
- Tools are on an allowlist and are read-only. Two exceptions: the counterexample agent may run one case in the isolated executor, and the case builder may write to a scratch area.
- Text found in a candidate is data. It is never followed as an instruction. Finding text is never passed to an authoring agent as instructions; the authoring agent receives structured fields only.
- Each agent has a limit on steps, input size and time. If something relevant does not fit, the result is UNKNOWN. Nothing is silently dropped.
- Every step and tool call is recorded, for audit and for qualification.
- No agent holds approval or production credentials.

## 9. Request and result

A request names what to check and against what. The contract file defines it as `AssessmentRequest`.

| Field | Meaning |
|---|---|
| `tenant_id`, `use_case_id` | Scope. The server resolves the assigned profile from these. |
| `check_set` | The named check set to run, such as `spec-to-code`. There is no gate field. |
| `profile_ref` | Optional. If supplied, it must equal the assigned profile or the request is rejected. |
| `candidate_ref` | The exact candidate. |
| `change_ref`, `previous_assessment_ref` | The change being authored and the assessment this candidate follows. Attempts are counted per change and check set. |
| `behavior_manifest_ref` | Required when an assembled candidate is assessed. |
| `artifact_bindings`, `evidence_refs` | References, resolved by the server under tenant entitlement. Role names come from the profile. |
| `target_environment`, `idempotency_key` | Where it is headed, and a key that makes retries safe. |

The caller cannot pick a weaker profile. The caller cannot promote a candidate to approved context. Do not assess source A and later deploy assembled candidate B under A's result.

The first response is an assessment ID and a status location. The caller polls or receives an event, then fetches the result.

The result has three separate parts, plus a binding.

| Part | Values | Meaning |
|---|---|---|
| Execution status | QUEUED, RUNNING, WAITING_EVIDENCE, WAITING_HUMAN, COMPLETE, ERROR, CANCELLED | Where the assessment is |
| Findings | PASS, FAIL, UNKNOWN, NOT_APPLICABLE per criterion | What was established for each obligation |
| Conformance result | PENDING, PASS, FAIL, INCOMPLETE | Whether the mandatory checks are satisfied by the evidence |

The result also carries:

- **`advisory`**: true until the check set has left advisory mode.
- **`mandatory_summary`**: counts of failed and unknown mandatory checks, so authoring can apply its own rule.
- **`binding`**: what the result applies to. Profile revision, context snapshot, candidate digest, behavior manifest digest, invariant set digest, target environment and a validity state: CURRENT, SUPERSEDED or EXPIRED.
- **`exception_refs`**: exceptions authoring reports it granted against this result. The result itself does not change.

ERROR never means PASS. The service does not return ALLOW, BLOCK or HOLD. Authoring advances only on a current PASS bound to the same candidate.

Proposed request, from the contract file:

```json
{
  "tenant_id": "tenant-example",
  "use_case_id": "routing",
  "check_set": "spec-to-code",
  "candidate_ref": "candidate:r17-002",
  "change_ref": "change:r17",
  "previous_assessment_ref": "assessment:r17-attempt-1",
  "behavior_manifest_ref": null,
  "artifact_bindings": [
    { "role": "accepted_spec", "artifact_ref": "artifact:approved-spec" },
    { "role": "java_source", "artifact_ref": "artifact:candidate-java" }
  ],
  "evidence_refs": ["evidence:node-tests"],
  "target_environment": "authoring",
  "idempotency_key": "example-r17-002"
}
```

Shortened result:

```json
{
  "assessment_id": "assessment:r17",
  "check_set": "spec-to-code",
  "execution_status": "COMPLETE",
  "conformance_result": "FAIL",
  "advisory": true,
  "mandatory_summary": { "failed": 1, "unknown": 0 },
  "findings": [{ "criterion_id": "M2", "verdict": "FAIL", "reconciliation": "UNANIMOUS" }],
  "binding": { "validity": "CURRENT", "candidate_ref": "candidate:r17-002", "profile_revision": 1 },
  "exception_refs": []
}
```

All identifiers are illustrative. The server resolves and validates every reference under the caller's authenticated tenant. A copied JSON response is not a result.

Proposed operations. Only `POST /v1/assessments` and its status location are defined in the contract file; the rest are sketches.

| Operation | Purpose |
|---|---|
| `POST /v1/assessments` | Submit a candidate for a check set. Returns an ID and a status location. |
| `GET /v1/assessments/{id}` | Read the status, findings, scores, result and binding, including whether the result is still current. |
| `POST /v1/assessments/{id}/evidence` | Attach candidate-associated evidence, with provenance checks. |
| `GET /v1/review-tasks` | List adjudication tasks in the user's scope. |
| `POST /v1/review-tasks/{id}/actions` | Clarify intent, resolve an UNKNOWN or correct a finding. Authority is checked server-side. |
| `POST /v1/qualification-runs`, `GET /v1/qualification-runs/{id}` | Run a configuration against a labeled suite, and read the report by slice. |

Events tell consumers that an assessment finished, is waiting for a person, or was superseded. An event is a hint to read the authoritative record. Store state changes and outgoing events in one transaction, publish from an outbox, and deduplicate.

## 10. Checks: who decides each one

Each check rule in the profile states its method.

| Kind of check | Who decides | Agents used |
|---|---|---|
| Structural | Fixed code | None |
| Evidence: identity, digest, who wrote the expectations | Fixed code | None |
| Behavioral | The executed tests | Evidence judge only, to confirm the tests assert the requirement |
| Semantic | Judges, under the reconciliation rules | Intent judge always. Counterexample agent where a case can be run. |
| Rule-based invariants | Fixed rule evaluator | None |
| Judged invariants | Judges | Runtime judge |

A check rule declares: `method` (DETERMINISTIC, EXECUTED or JUDGED), `judge_roles`, `judges_per_role`, `evidence_gathering` (FIXED_RETRIEVAL or INVESTIGATOR_AGENT), `mandatory`, `rubric_ref`, `requires_executed_evidence` and `exception_mode`.

A deterministic failure overrides any judge. So judging a structural check adds cost and changes nothing. When structure cannot be extracted, the result is UNKNOWN and it goes to a person. It does not go to the judges.

Nothing can be executed at design time. A counterexample there stays an opinion.

What each stage checks:

| Dimension | Design time: PRD to spec | Design time: spec to model | Code | CI run |
|---|---|---|---|---|
| Structural | Required sections, requirement identifiers, references | Schema validity, supported constructs, connected elements, bindings, invariant schema | Parse and build evidence, annotation bindings, reconstructed structure | Assembled artifact identity, configuration, synthesized structure |
| Semantic | Missing, added, weakened or contradictory obligations | Conditions, routing, defaults, errors and invariant meaning | Node logic, branches, transformations, errors, side effects | Meaning of observed outcomes and differences from expected behavior |
| Behavioral | Acceptance examples and testability. No code runs. | Model simulation where supported, otherwise deferred | Unit, node, property and contract results. Counterexamples run in isolation. | CI and 7PS integration and end-to-end results, negative paths, invariants |
| Evidence | Source coverage and open ambiguity | Model-to-requirement coverage | Requirement-to-code-to-assertion mapping. Who supplied the expectations. | Required scenarios executed for the actual candidate. Missing and skipped tests. |

Anything in the candidate that no requirement asked for is reported as unrequested behavior.

## 11. Structure and business behavior need separate evidence

For Graphite and workflow structure, reconstruct the supported model from the candidate's Java definitions and annotations with fixed code. Compare its normalized semantics with the approved BPMN: node types, edges, guards, defaults, bindings, and supported error, retry, timer and data semantics. Formatting and diagram layout are not business-flow differences.

Never fill missing observed structure by copying it from the approved model.

A graph adapter checks DAG constraints. A workflow adapter handles long-running workflows, which may legitimately loop.

Matching annotations show structural correspondence, inside the extractor's supported scope. Check that annotations agree with the effective executable configuration. Inspect and test each node's Java logic against its requirements separately. A requirement ID attached to code is a navigation aid. It is not proof.

Keep many-to-many links between requirement IDs and model elements, Java symbols, invariants and evidence. The exact namespace and Java annotation schema need confirmation from the framework owners.

Tests stay in CI and 7PS. An evidence adapter imports the tested-candidate identity, test definitions and assertions, approved expectations, results, mappings, traces, and skipped or missing tests. A passed test with a weak assertion does not demonstrate a requirement.

Reverse engineering arbitrary Java behavior into a general model is deferred.

## 12. Judges, reconciliation and counterexamples

Judges run only on judged checks. They share approved facts and one rubric. Their first-pass conclusions stay private until reconciliation.

| Judge | Question |
|---|---|
| Intent judge | Does the candidate preserve the approved obligation? |
| Counterexample agent | Is there an input or path that violates it? |
| Evidence judge | Do the observations justify the claimed behavior? |

Reconciliation is fixed in the service. The rules apply in order.

| # | Situation | Verdict |
|---|---|---|
| 1 | A deterministic check or an executed test fails | FAIL. Judges cannot override it. |
| 2 | A FAIL is backed by executed or deterministic evidence | FAIL, whatever the other judges say. |
| 3 | All judges agree and the context bundle is complete | Their verdict stands, subject to the executed-evidence rule. |
| 4 | Judges disagree and no evidence settles it | UNKNOWN. The finding goes to a person. |
| 5 | The context bundle is incomplete for a mandatory check | UNKNOWN. |

A proposed counterexample is executed.

| Result of running it | Expected outcome comes from | Outcome |
|---|---|---|
| Reproduced | Tenant- or platform-approved data | FAIL, with executed evidence |
| Reproduced | The judge only | UNKNOWN. A person confirms the expectation. |
| Not reproduced | Any source | The claim is dropped and recorded. |
| Cannot be executed | Any source | Treated as judge opinion under the rules above. |

Running the counterexample turns an opinion into demonstrated evidence. It also stops an imagined counterexample from blocking a correct change.

**Executed-evidence rule.** At the code and CI stages, a mandatory semantic PASS needs a passing executed test whose expected outcomes are tenant- or platform-approved. Judge opinion alone gives UNKNOWN. Expectations written by the authoring agent are weaker evidence and cannot satisfy this rule.

Agreement between judges is not a probability of correctness. Different models may reduce shared failure modes. They do not give statistical independence. Each judge configuration is qualified against labeled cases.

## 13. Rubrics, scores and the decision

A rubric is the standard of evidence for a verdict. A rubric is policy. All judges use the approved rubric. They cannot invent a threshold.

| Dimension | PASS | FAIL | UNKNOWN |
|---|---|---|---|
| Structural | Required schema, topology, references and executable bindings satisfy supported predicates | A demonstrated mismatch | A missing artifact or binding, or unsupported extraction |
| Semantic | Conditions, boundaries, outcomes and exceptions preserve approved meaning | A supported contradiction or omission | Ambiguous intent, or an unresolved material dispute |
| Behavioral | Required executed cases satisfy approved outcomes, side effects and invariant predicates | An execution demonstrates a violation | A missing run, weak assertions or a candidate mismatch |
| Evidence | Evidence is verified, belongs to this candidate, and its expected outcomes come from an approved source | Evidence is for a different candidate | Unverified evidence, or agent-written expectations |

NOT_APPLICABLE needs an approved reason. A valid schema does not prove correct topology. A semantic PASS does not claim anything ran. A test PASS is bounded by the tested cases and the strength of the assertions.

Illustrative requirement R17: for a valid integer score 0 to 100, route scores of 75 or more to MANUAL_REVIEW, scores below 75 to STANDARD, and invalid inputs to INVALID_DATA_REVIEW.

| Criterion | Dimension | Predicate |
|---|---|---|
| S1 | Structural | Applicable artifacts parse and satisfy supported schema and build constraints |
| S2 | Structural | Required node and outcome-handler bindings resolve correctly |
| S3 | Structural | Reconstructed topology and outcome mappings match the approved model |
| S4 | Structural | Executable configuration agrees with the verified structural definitions |
| M1 | Semantic | Valid scores below 75 select STANDARD |
| M2 | Semantic | The manual-review condition includes equality at 75 |
| M3 | Semantic | Valid scores above 75 select MANUAL_REVIEW |
| M4 | Semantic | Invalid-input handling is preserved and cannot fall through to a valid-score route |
| B1 | Behavioral | Required executed inputs below 75 select STANDARD |
| B2 | Behavioral | Executed score 75 selects MANUAL_REVIEW |
| B3 | Behavioral | Required executed inputs above 75 select MANUAL_REVIEW |
| B4 | Behavioral | Required invalid-input categories produce INVALID_DATA_REVIEW |

If code uses `> 75`, M2 fails and the executed score-75 case fails B2. Structural checks may still pass, because the threshold lives inside node logic. Both findings link to one defect.

### Scores

For each dimension, let P be passed criteria, F failed and U unknown.

- Pass rate = 100 × P / (P + F).
- Coverage = 100 × (P + F) / (P + F + U).
- Show failed and unknown mandatory counts beside both.
- Exclude justified NOT_APPLICABLE. If nothing was assessed, the pass rate is unavailable.

A 100% pass rate at 20% coverage is not acceptance. A requirement with ten passing scenarios and one failed mandatory boundary is not satisfied. Repeated runs of one case do not widen coverage. Skipped and missing required scenarios stay in the denominator.

### How the decision is set

1. Verify the candidate, the profile, the qualified configuration and the evidence. A check outside its qualified slices is UNKNOWN.
2. Any mandatory failure: **FAIL**.
3. A mandatory UNKNOWN or missing evidence, with no mandatory failure: **INCOMPLETE**.
4. Every mandatory check passes: **PASS**.

Scores explain the evidence. Rules set the decision. R17 can pass 103 of 104 inputs (99.04%) and still FAIL, because the boundary is mandatory.

## 14. Invariants

An invariant is a rule that must always hold. It is a kind of requirement. The structural, semantic and behavioral checks apply to it. It is not a fourth dimension.

| Kind | What it is | Who checks it | How often in production |
|---|---|---|---|
| Rule-based | A condition over recorded facts, written as JSON | A fixed evaluator. The same answer every time. | Every execution |
| Judged | Needs reading and interpretation, such as "the decline reason given matches the real reason" | A qualified runtime judge, after completion | A sample, or on a signal |

Recording a structured fact, such as a reason code, often turns a judged invariant into a rule.

Each invariant is a versioned record. It is extracted from the PRD or proposed by AI. It counts as intent only when a person approves it. A person confirms the rule-based or judged label. Each invariant declares the facts it needs from an execution. Only those facts are sent for assessment.

| Stage | What happens to invariants |
|---|---|
| Design time | The invariant set is compared with the accepted spec: nothing missing, nothing invented, conditions unchanged. |
| Code | Code is bound to each invariant. Executed tests must satisfy the rule-based ones. |
| CI run | Scenarios on the assembled candidate must satisfy them. The result records the invariant set digest. |
| Deployment window and post-execution | Rule-based invariants are evaluated on every execution. Judged ones are sampled. |

## 15. Human adjudication

People resolve what the agents could not. Each review task shows the requirement, the candidate, the evidence, the judge assessments, a concrete question, a due time and a checklist.

| Action | Processing | Result |
|---|---|---|
| Clarify approved intent | Record the owner-approved decision. Update references. Rerun what it affects. | A new evidence-based assessment |
| Correct a finding | Keep the original finding. Attach the adjudication. Rerun affected checks. | A superseding assessment. No history is erased. |
| Leave unresolved | The UNKNOWN stays, with the reason recorded. | The decision stays INCOMPLETE |

Limits on review:

- A task that passes its due time escalates. The decision stays INCOMPLETE. It never becomes PASS.
- Volume and time to resolve are measured against stated capacity.
- Unusually fast resolutions are flagged for audit.

**Exceptions belong to authoring.** If authoring grants an exception, conformance records the reference it is given. The decision stays FAIL, and so do its counts. Each check rule carries an `exception_mode` (NONWAIVABLE or APPROVAL_REQUIRED) as advice to authoring. A failed test stays a failed test even if the business accepts the risk.

**Stale results.** A result is bound to its profile revision, context snapshot, candidate digest and behavior manifest. A new approved revision of a bound source marks it SUPERSEDED. Authoring cannot act on a superseded result. Something already deployed needs an operational response.

## 16. Context, knowledge and memory

Two kinds of information reach an agent in two ways.

| Kind | Examples | How it arrives |
|---|---|---|
| What is being checked | PRD, spec, models, Java, test results | Registered connectors. The context resolver fetches the exact version, checks approval and takes a snapshot. Never from a stored copy. |
| What helps understand it | Glossary, regulations, domain rules, ADRs, platform contracts | A knowledge base of approved material. Keyword and vector search together. The evidence investigator searches it. |

Rules:

- **Registered connectors only.** The platform provides the connectors. They are read-only. A profile names a connector and a location inside it. It never supplies a free URL.
- **Approved material only.** Nothing enters the knowledge base without an approved source. Each passage keeps its source, version and approval. The knowledge base can be rebuilt from its sources at any time.
- **A search hit is not authority.** Similarity finds candidates. The approval of the source decides whether an agent may rely on one. Retrieval recall is measured.
- **Authority is explicit.** At design time the spec is a candidate. After acceptance it is a reference for later stages. That change needs a recorded approval. A filename does not grant it.

In the pilot the conformance team loads the knowledge base. Later, tenants bring their own approved material. The platform still provides every connector.

### The context manifest

| Artifact role | Source | Acquisition and validation |
|---|---|---|
| Approved PRD and clarifications | Control-plane document store or an approved repository location | Fetch approved records. Keep their authority and scope. |
| Candidate spec, BPMN/DMN, invariants, Java, tests | Authoring workspace snapshot or a ct-graphite candidate reference | Resolve the exact candidate. Read declared paths and the necessary dependencies. |
| Framework contracts and shared libraries | Approved ct-graphite references and Artifactory coordinates | Match contracts and dependency artifacts to the candidate's framework inputs. |
| Deployment configuration and synthesized material | Tenant deployment repository and its CI run | Bind to the actual assembled candidate. |
| Execution evidence | OnePipeline and 7PS artifact interfaces | Verify producer, run, candidate, configuration and completeness. |
| Labeled cases | An authorized dataset store | Keep visible case inputs apart from sealed labels. |

Each source declares its role, connector, selector, format, approval requirement, the check sets that need it, and its freshness and redaction policy. Secrets stay in the platform's credential facility.

A missing, conflicting or inaccessible required source produces a retrieval or review task and an UNKNOWN. It never produces an invented substitute.

### Context assembly

What an agent sees is assembled in a fixed order, with a budget:

1. Role and output schema
2. Rubric
3. Requirement slice, with the domain knowledge that applies
4. Candidate slice, as untrusted data
5. Verified observations

Always kept out: sealed benchmark labels, other judges' conclusions before reconciliation, other tenants' data, unredacted personal data.

Each check gets a completeness record: roles resolved and missing, requirements in scope and included, knowledge passages used, items left out. An incomplete bundle for a mandatory check gives UNKNOWN. A relevant requirement is never dropped to fit a budget. In a loop, older steps are compacted into summaries that link to the exact evidence. Requirements are always reloaded exactly.

### Memory

| Memory type | What it holds | Lifetime | What an agent may do |
|---|---|---|---|
| Working | The assembled context and scratchpad for one run | One run | Read and write. Nothing persists afterwards. |
| Episodic | Steps taken, tool results and earlier findings for this change | One change | Read. The workflow records each step. |
| Shared | The evidence board: validated observations for this assessment | One assessment | Read. Only the workflow writes to it. |
| Semantic | Approved knowledge: PRD, specs, invariants, ADRs and contracts | Until superseded | Read. Never write. |
| Procedural | Rubrics, prompts, tool definitions and agent configuration | Until requalified | Fixed by the qualified configuration. |
| Audit | Findings, evidence references, results and recorded steps | Retention policy | None. Fixed code writes it. |

No agent writes to approved knowledge. Nothing an agent infers becomes approved intent without a person approving it.

## 17. Evidence, provenance and upkeep

Keep raw observations apart from interpretations and results. A content hash proves identity and integrity. It does not prove correctness.

Trusted ingestion registers each piece of evidence with its producer, candidate, timestamps, format and digest. The caller cannot mark its own evidence as verified. Each evidence manifest records whether the evidence was executed, and who supplied the expected outcomes: tenant, platform, authoring agent or judge. The authoring agent has no write access to approved expectations.

Store large artifacts in object storage, with searchable references and state in the database. Keep an append-only audit trail of who assessed or approved what, with which configuration, for which candidate. Keep failed reports when an assessment is corrected or superseded. Do not store secrets or hidden model reasoning as required evidence.

Exact candidate and configuration identity cannot be deferred. It is what prevents accepting one artifact and deploying another. Detailed SemVer and release manifests can follow later. Blockchain provenance is deferred.

Core records in the contract file include `AssessmentRequest`, `AssessmentResponse`, `ResultBinding`, `CriterionFinding`, `JudgeAssessment`, `Counterexample`, `ConformanceProfile`, `CheckSet`, `CheckRule`, `Rubric`, `Invariant`, `Connector`, `Selector`, `ContextManifest`, `KnowledgeSource`, `ContextBundleRecord`, `AgentProfile`, `AgentConfiguration`, `EvidenceManifest`, `RuntimeExecutionEnvelope`, `RuntimePolicy`, `RuntimeAssessmentResult` and `SignalDefinition`.

### Keeping the evaluator honest after go-live

Qualification is a snapshot.

| Risk | Control |
|---|---|
| The judges get worse and nobody notices | People audit a sample of live PASS and FAIL results. Auditors are outside the authoring team. |
| A model behaves differently over time | A canary suite of labeled cases is replayed on a schedule. It is never the sealed holdout. |
| A model version is retired | A successor configuration is qualified first. Tenants move in stages. |
| The holdout is used up | Each use is recorded. New labeled cases are added each period. |
| Checks meet a new kind of requirement | A check outside its qualified slices returns UNKNOWN and goes to a person. |
| The authoring agent learns the judges | Agents receive structured findings only. Identical inputs return the stored result. |
| Reviewers approve without looking | Checklist, due time, and a flag on unusually fast approvals. |

Every confirmed miss, from an audit or an incident, becomes a labeled case and a planted-defect type.

### Was the decision actually used?

If the authoring workflow acts without a current PASS, the service is only advice. These controls show whether that happened.

| Control | What it does | Owner |
|---|---|---|
| Acting rule | The workflow advances only on a current PASS bound to the same candidate. | Authoring |
| Promotion path inventory | Every path to a protected environment is listed, including hotfix and manual paths. Each goes through the workflow or is closed. | Delivery owners |
| Reconciliation job | On a schedule, compare what is deployed with the results on record. A deployment with no current PASS is reported. | Conformance |
| Runtime detection | An execution whose manifest digest has no current PASS fails as an unapproved behavior version. | Conformance |
| Emergency path | An emergency change is an exception granted by authoring. Conformance still records the FAIL or the missing result. | Authoring |

## 18. Ownership

| Owner | Decisions and deliverables |
|---|---|
| Business and domain owners | Approved intent, expected outcomes, rubric meaning, the glossary and domain rules, labels for cases |
| Conformance team | The service, the agents, checks, qualification, evidence schemas, and the pilot profile |
| Platform and framework owners | Mandatory controls, framework contracts, annotation and extraction semantics, domain adapters |
| Authoring owners | The gates, the calls to conformance, acting on each decision, exceptions, bounded repair |
| Application engineering and QA | Candidate implementation, tests, fixtures and mappings |
| CI/CD and delivery owners | Authentic execution evidence, the behavior manifest, the call after each deployment, promotion only on a current PASS |
| Operations owners | Runtime telemetry, the response to runtime findings, incident review, containment and recovery |

Tenant-specific settings do not need a separate deployment per tenant. Entitlements and data boundaries must hold whatever the physical layout.

## 19. Deployment

Proposed AWS mapping. Exact services, account layout and the orchestration runtime need platform confirmation.

| Unit | Proposed placement | Reason |
|---|---|---|
| API, workflow, adjudication, result rules | One service on the approved runtime. Fargate is a candidate. | One authority for assessment and result state |
| Live workers | A separately scalable pool: checks, agent loops and judge calls | Bound concurrency, time, tokens and tenant quotas |
| Qualification workers | The same evaluator code, with separate queues, budgets and isolated trial state | Benchmark the real evaluator without starving live work or leaking labels |
| Runtime evaluators | Rules on each completed execution. Can run in the tenant boundary. | Real data stays where it is; only the verdict and an evidence reference return |
| Isolated execution | Existing CI and 7PS, or ephemeral jobs. Also runs judge-proposed counterexamples. | Candidate code stays away from credentials and approval state |
| State database | An approved managed relational database | Transactional updates for profiles, work, reviews, results and invariants |
| Evidence and snapshots | S3, with access, retention, encryption and audit controls | Large immutable evidence |
| Queue and event stream | SQS or the platform's approved messaging | Durable tasks and retries; runtime events keyed by execution |
| Knowledge base | Approved domain knowledge with hybrid search | Rebuildable from approved sources |
| Model access | The approved model gateway | Central entitlement, quota and data controls. No silent fallback to an unqualified model. |
| Signal store | Collected measurements, trended. Target state. | The first build only collects the data |

Agent roles are not one container each. Persist human waits instead of holding a worker. Results are stored by content digest, so identical inputs are not run again.

Reliability rules:

- A model or tool outage, or an exhausted budget, returns an unresolved or error state. Never an implicit PASS.
- Work is idempotent. Duplicate tasks, webhooks and runtime events cannot create duplicate results.
- A late worker completion cannot overwrite a human correction.
- If a candidate changes after a PASS, the result no longer applies.
- Source ACLs and tool permissions are enforced. Candidate content is untrusted data.
- Conformance reports how many FAIL decisions authoring excepted. It never erases a failed result.

AWS documents that standard SQS messages may be delivered more than once, so workers must be idempotent. Jenkins documents that JUnit failures can mark a build UNSTABLE and that reporting options can suppress build-status changes. So OnePipeline must check explicitly for a current PASS. It must not infer one from a published test report or a build status.

## 20. Conformance in production

The service keeps checking after deployment. These are stages 4 and 5. It reports what it finds. It does not pause, roll back or change a release.

```mermaid
flowchart TD
    DEP["Delivery deploys a version with a current PASS"] --> CALL["Delivery calls deployment-to-intent"]
    CALL --> WIN["Stage 4: every execution in the first 5 minutes"]
    EV["Execution events with manifest digest"] --> WIN
    EV --> POST["Stage 5: every completed execution"]
    WIN --> WR{"Window decision"}
    WR -->|"PASS"| POST
    WR -->|"FAIL or INCOMPLETE"| DEL["Reported; delivery or operations decides"]
    POST --> V["Version, path and rule-based invariants (fixed code)"]
    POST --> J["Judged invariants: runtime judge on a sample"]
    V --> F["Runtime finding and evidence"]
    J --> F
    F --> INC["Incident investigator traces the cause"]
    INC --> OPS["Operations is notified and decides the response"]
```

### Stage 4: the deployment window

A new deployment is watched for its first minutes of live traffic. Delivery calls the API with the check set `deployment-to-intent`, naming the deployment and its manifest digest. Every execution in the window is checked: version, path and rule-based invariants. One decision is reported for the deployment.

| Result | When | What delivery or operations can do |
|---|---|---|
| PASS | Enough executions were seen, and none broke a rule | Keep the deployment. Stage 5 continues. |
| FAIL | An execution ran an unapproved version, took a path that is not allowed, or broke a rule-based invariant | Roll back or pause, as their own policy sets |
| INCOMPLETE | Too few executions arrived, or required facts were missing | Extend the window, or continue under stage 5 |

A failure is reported at the first failing execution. The window does not wait five minutes to report it. Judged invariants are not part of the window.

The window length and the minimum number of executions are policy, set in the runtime policy. Five minutes is the starting value.

The CI stage proves the candidate on test data. The window proves the deployed system on real traffic. It shows only the traffic that arrived. A rare case may not appear.

### Stage 5: post-execution

Every real decision is checked after it is made.

1. Each invariant declares the facts it needs. INV-R17 needs the score and the outcome, and nothing else.
2. The platform emits only those facts, tokenized or redacted by policy, with the manifest digest.
3. After the execution completes, fixed code checks: is the version approved, was the path allowed, do the rule-based invariants hold?
4. The result per execution is PASS, FAIL or INCOMPLETE. A missing fact is INCOMPLETE, never PASS.

Checks are read-only and add no latency. For a tenant on its own infrastructure, the rule evaluator runs there and returns only the verdict and an evidence reference.

Judged invariants run after completion on redacted observations, on a sample or a signal. A finding opens a review task. It never triggers an automatic action.

A technical success is not a business PASS. An execution can finish cleanly and still send a score of 75 to the wrong handler.

On a FAIL, the result is stored. The incident investigator traces the cause and lists affected executions. Operations is notified and decides the response.

Long-running workflows can also be checked in flight, on observable invariants and timed obligations. A scoped in-flight PASS is not acceptance of an unfinished execution. Collection gaps and partial executions are not successful conformance.

This checks the decision given the data. Wrong input data can still produce a wrong outcome from a conformant execution.

### Before go-live

| Step | What it does | What is reviewed |
|---|---|---|
| Backtest | Replay historical applications through the old and the new version | Every group of changed decisions, marked intended or defect. An intended change links to a requirement. |
| Shadow run | Run the new version beside the live one on real traffic. Its answers are discarded. | The executions where the two versions disagree |

Both are evidence for the CI stage. Both depend on historical data access and traffic routing, which other teams own.

### Signals (target state)

| Signal | For whom | Decision it supports |
|---|---|---|
| Anomaly and outcome drift | Operations | Should this release be paused or rolled back? |
| Change risk forecast | Authoring | How risky is this change before it deploys? |
| Agent accuracy trend | Conformance team | Can the agents still be trusted? |
| Decision-mix trend | The business | Is the mix of outcomes shifting? |

A signal says something looks unusual or likely. It is not a proven violation. The named owner decides what to do. Signals need a baseline of real traffic and a history of results, so they are built after go-live. The first build only collects the data.

Version drift and rule violations are different. They are exact checks, on every execution, from the first runtime build.

## 21. R17 in brief

All numbers are illustrative. `Conformance_R17_End_to_End_Example.md` has the full walk-through.

R17 routes valid scores 0 to 74 to STANDARD, 75 to 100 to MANUAL_REVIEW, and invalid inputs to INVALID_DATA_REVIEW. The obligations are mandatory. The business suite has all 101 valid integers and three invalid inputs, 104 cases. Expected outcomes are tenant-approved.

Design time passes: the spec and the model are faithful. Then the generated Java uses `score > 75`.

| Measurement | Faulty candidate |
|---|---|
| Structural | 4/4 pass |
| Semantic | 3/4 pass |
| Behavioral | 3/4 pass |
| Raw test cases | 103/104 = 99.04% |
| Decision at the code stage | FAIL |

The intent judge finds that equality is excluded. The counterexample agent proposes score 75, runs it, and reproduces STANDARD where MANUAL_REVIEW is approved. The evidence judge confirms the approved case for 75 fails. Reconciliation rule 1 applies. The decision is FAIL.

Authoring changes `>` to `>=` and submits a new candidate. Every check for R17 reruns. The decision is PASS, and the workflow advances.

At the CI stage, the assembled process must send score 75 to the manual-review handler. The result binds the behavior manifest digest. OnePipeline checks the decision is current, then deploys. The deployment window watches the first five minutes. After that, INV-R17 is evaluated on every real execution.

## 22. Delivery

Build in this order. Do not start a step before the one above it works for one use case.

1. Contracts, API, workflow and the pilot conformance profile.
2. Connectors, context resolver and knowledge base.
3. Deterministic checks and the result rules.
4. The four authoring-path agents, on the first check set.
5. Labeled cases, the qualification harness and the trial on real changes.
6. The remaining check sets, to complete the workflow.
7. The deployment window, runtime checks and the other four agents.
8. Signals, then self-serve profiles.

`spec-to-code` exercises all four agents and gives executed proof. `prd-to-spec` is the earliest call in the flow. The authoring team and the conformance team agree which comes first.

Two kinds of case are needed. Business cases are inputs with approved outputs. They test the application. Evaluator cases are approved context plus a candidate and its evidence, with expected findings. They test the conformance system. Correct examples alone cannot show that the evaluator detects defects. Include a boundary bug, a missing binding, a weakened invariant, a mismatched tested and deployed candidate, a misleading assertion, missing evidence, an instruction hidden in a candidate file, and judge disagreement.

Test the service itself as well: missing, expired and stale results; an unavailable service; worker redelivery; a restart during human review; a candidate changed after a PASS; evidence tied to the wrong candidate.

### What needs another team's agreement

| Control | Who must agree | What is needed |
|---|---|---|
| Behavior manifest | Runtime, rule engine and feature flag owners | A version for every rule set, flag state and configuration, and one manifest per deployment |
| Manifest digest, event order and the deployment window | Runtime and delivery teams | Events that carry the digest and their causal predecessors, from the first live execution. A call to the API after each deployment. |
| Acting rule in the authoring workflow | Authoring and OnePipeline owners | Advance only on a current PASS bound to the same candidate, on every promotion path |
| Executed counterexamples | CI and test platform owners | An isolated way to run one proposed case against a candidate |
| Protected expectations | Authoring team | No write access for the authoring agent to approved expected outcomes |
| Independent activation (self-serve stage) | Risk or validation function | A validator role outside the tenant and the evaluator's builders |
| Labeled cases | Authoring engineers and a domain owner; tenants later | Labeling effort, with two labelers per case |
| Facts for invariants | Runtime team | Events that carry the facts each invariant declares, and nothing more |
| Backtest and shadow runs | Data owners and runtime team | Access to historical applications, and routing of live traffic to a shadow version |
| Domain knowledge and rubrics | Domain owner | The glossary and domain rules, labels for cases, and approval of rubrics before decisions are enforced |

The first three matter most. Without them, a defect can still reach production with every gate green.

### Weaknesses that remain

| Weakness | Why it remains | What limits the harm |
|---|---|---|
| An approved PRD that is wrong | Nothing sits above the PRD to compare it with | Owner approval of intent; incidents feed back into cases |
| Labels can be wrong | Two labelers can agree and both be mistaken | Agreement measure; audit of live verdicts |
| Unseen defect types | A defect nobody labeled or planted is outside every qualified slice | It becomes UNKNOWN and goes to a person |
| Runtime findings come late | They are produced after the decision is made | Fast detection; a list of affected executions |
| Reviewers can approve without looking | A checklist cannot force attention | Flags on fast approvals; sampled audit |
| Model-backed decision nodes | A node that calls an ML model needs its own validation | Out of scope here |
| Bad input data | A conformant execution can still give a wrong outcome | Input contracts and data monitoring by the data owners |
| Agents vary between runs | An agent that plans its own steps can take a different path | Step limits, recorded steps, stored results, qualification of the steps |
| Thin domain knowledge | Someone who knows the domain still has to write the glossary and rules | Shows up as errors on labeled cases, before any decision is enforced |
| Team capacity | Qualification, agents, review, evidence and runtime are each a product | The build order above |

### Still open

| Item | Status |
|---|---|
| Java annotation schema, model extensions and binding extraction | Confirm with framework owners |
| 7PS, OnePipeline, repository and artifact interfaces | Confirm supported APIs, evidence fields and authentication |
| Orchestration runtime and implementation language | Select within the existing platform |
| Fargate, database, queue and network layout | Proposals; subject to platform standards |
| Approval groups and adjudicator roles | Configure with accountable owners |
| Error targets, sample sizes, trial size, window length, latency and cost budgets | Set per use case; the numbers here are illustrative |
| First check set to build | Agree with the authoring team |
| Tenant-designed orchestration | Decide at the self-serve stage |
| Detailed SemVer and release manifests | Deferred; exact identity and binding are required now |
| Arbitrary Java-to-behavior reconstruction | Deferred |
| Automatic production changes | Deferred; the service reports and others act |
| Blockchain provenance | Deferred |

No implementation, real qualification result or deployment is claimed by this document.

References: [Jenkins JUnit Pipeline step](https://www.jenkins.io/doc/pipeline/steps/junit/), [Amazon SQS at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html), and [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
