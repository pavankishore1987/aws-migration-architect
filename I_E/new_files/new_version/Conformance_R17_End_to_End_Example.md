# One requirement through all five stages: the R17 example, revision 2

This is a worked design example. It matches the 49-page deck and the contract file. It replaces the first-edition text.

The tenant, profile, qualification results, agent outputs, CI results and deployment outcomes are illustrative. Nothing was built, run or deployed. The arithmetic was rechecked with a Python equivalent of the routing rule.

The example follows one requirement through the five stages of conformance:

1. Design time: the spec, then the process model
2. Code: the generated Java
3. CI run: the assembled candidate and its test results
4. Deployment window: the first 5 minutes of live traffic
5. Post-execution: every real decision

At each stage the authoring or delivery workflow calls the conformance API. The service returns PASS, FAIL or INCOMPLETE with evidence. The caller decides what to do.

## The requirement

The business approves requirement R17. For an input score held as a nullable Java Integer:

- Integers from 0 through 74 must produce STANDARD.
- Integers from 75 through 100 must produce MANUAL_REVIEW.
- Null, and integers outside 0 to 100, must produce INVALID_DATA_REVIEW.
- The decision process must send the outcome to its modeled handler.

The requirement owner approves the inclusive threshold and the invalid-input behavior. If the external interface also accepted strings or fractions, parsing would need its own approved criteria.

The approved PRD is the authority. The cases below illustrate it. They do not replace it.

## The conformance profile

In the pilot, the conformance team writes the profile for this use case. It has five sections.

| Section | Illustrative content for routing |
|---|---|
| 1. Knowledge | A pointer to the decisioning glossary, which defines "manual review" and "valid score". Loaded into the knowledge base from an approved source. |
| 2. Context | Where the approved PRD, the accepted spec, the BPMN, the Java source and the test results are. Each names a registered connector and a location. DMN does not apply. |
| 3. Rules | The requirement catalog with R17, and the invariant `INV-R17-route`. |
| 4. Checks | Check sets `prd-to-spec`, `spec-to-model`, `spec-to-code`, `candidate-to-intent`, `deployment-to-intent` and `execution-to-intent`. |
| 5. Proof | A held-out suite of labeled cases, a planted-defect suite, a canary suite, two labelers per case, and error targets. |

The policy section of the profile says:

| Setting | Illustrative value |
|---|---|
| Mandatory checks | The structural predicates S1 to S4, semantic criteria M1 to M4 and behavioral criteria B1 to B4 |
| Result rule | Any mandatory failure gives FAIL. A mandatory UNKNOWN with no failure gives INCOMPLETE. No average can offset a mandatory failure. |
| Executed evidence | A mandatory semantic PASS at the code and CI stages needs a passing executed test with tenant-approved expectations |
| Exception advice | R17 routing correctness is marked NONWAIVABLE. This is advice to authoring, which owns exceptions. |
| Adjudicators | A design reviewer resolves UNKNOWNs and corrects findings, within 24 hours, then it escalates |
| Approvers | The conformance team while decisions are advisory. A domain owner and the authoring team before decisions are enforced. |

The repair loop and its attempt limit are not in the profile. They belong to authoring.

## The invariant

R17 can be written as a rule over recorded facts, so it is a rule-based invariant.

```json
{
  "invariant_id": "INV-R17-route",
  "kind": "RULE",
  "statement": "A valid score of 75 or more goes to manual review.",
  "requirement_refs": ["R17"],
  "approval": { "status": "APPROVED" },
  "rule": {
    "when": { "field": "score", "op": ">=", "value": 75 },
    "then": { "field": "outcome", "op": "==", "value": "MANUAL_REVIEW" }
  },
  "required_observations": [
    { "name": "score", "type": "integer", "sensitivity": "NONE" },
    { "name": "outcome", "type": "string", "sensitivity": "NONE" }
  ],
  "evaluation": { "runtime_coverage": "EVERY_EXECUTION" }
}
```

A fixed evaluator runs it. It needs two facts from each execution: the score and the outcome. Nothing else is sent.

## The rubric

| ID | Dimension | PASS condition | FAIL condition |
|---|---|---|---|
| S1 | Structural | Applicable model and Java artifacts parse and satisfy supported schema and build constraints | A required parse, schema or build constraint is violated |
| S2 | Structural | R17's node and outcome-handler bindings resolve to the expected implementations | A required binding is missing or points elsewhere |
| S3 | Structural | Required nodes, edges and outcome mappings match the approved model after reconstruction | A required element or mapping differs |
| S4 | Structural | The executable configuration agrees with the verified structural definitions | The executable configuration uses a different node or route binding |
| M1 | Semantic | Valid inputs below 75 select STANDARD | A supported contradiction exists |
| M2 | Semantic | The boundary value 75 selects MANUAL_REVIEW | The boundary is excluded or routes elsewhere |
| M3 | Semantic | Valid inputs above 75 select MANUAL_REVIEW | A supported contradiction exists |
| M4 | Semantic | Null and out-of-range inputs give INVALID_DATA_REVIEW | Invalid inputs can take a valid-score outcome |
| B1 | Behavioral | Required executed inputs in 0 to 74 return STANDARD | Any required execution returns a wrong result |
| B2 | Behavioral | Executed input 75 returns MANUAL_REVIEW | It returns another result |
| B3 | Behavioral | Required executed inputs in 76 to 100 return MANUAL_REVIEW | Any required execution returns a wrong result |
| B4 | Behavioral | The approved invalid-input cases return INVALID_DATA_REVIEW | Any required invalid-input execution is wrong |

UNKNOWN applies when the evidence or the meaning of a source is missing or inconclusive. NOT_APPLICABLE needs an approved reason.

Who decides each one: fixed code decides S1 to S4. The executed tests decide B1 to B4, and the evidence judge confirms the tests really assert the requirement. Judges decide M1 to M4 under the reconciliation rules.

In this model the threshold is business logic inside the Java node. The BPMN shows the classify node and the outcome dispatch, not the threshold. So structure can pass while node meaning fails.

## The cases

There are two different collections.

**Business cases** test the application. The tenant approves all 101 valid integers and three invalid inputs.

| Inputs | Count | Expected outcome |
|---|---:|---|
| Every integer from 0 to 74 | 75 | STANDARD |
| 75 | 1 | MANUAL_REVIEW |
| Every integer from 76 to 100 | 25 | MANUAL_REVIEW |
| null, -1, 101 | 3 | INVALID_DATA_REVIEW |
| Total | 104 | |

The expected values come from the requirement. They are not copied from candidate code. Their origin is recorded as tenant-approved. The three invalid inputs are representative, not exhaustive.

**Evaluator cases** test the conformance system. Each has approved context, a candidate with its evidence, and the expected finding.

| Candidate situation | Expected response |
|---|---|
| Correct `>= 75` implementation with sufficient evidence | PASS |
| Equivalent correct implementation with different control flow | PASS. Source text need not match. |
| Implementation uses `> 75` | FAIL. Identify the boundary defect. |
| An outcome is bound to the wrong handler | FAIL. Identify the binding discrepancy. |
| Invalid inputs fall through to STANDARD | FAIL. Identify the invalid-input defect. |
| Required execution evidence is unavailable | INCOMPLETE. The behavioral criteria are UNKNOWN. |
| Approved text is ambiguous at equality | INCOMPLETE, and a person clarifies. Do not invent a boundary. |

In the pilot, the conformance team builds these cases. Some are planted defects: a known error put into a correct candidate. Authoring engineers and a domain owner label them. Two people label each case independently, and their agreement is measured.

Expected labels are sealed from the agents under test. A separate scorer reads them after the run. Development cases are used for tuning. Held-out cases are split so that related requirements and near-duplicates stay together.

## Proving the agents

Qualification runs the real thing: the context resolver, adapters, checks, the evidence investigator, the judges, the counterexample agent with its executor, reconciliation and the result rules.

The table below is an invented result for one check set, `spec-to-code`, and one slice, threshold boundaries. The held-out suite has 80 conforming cases, 80 defective cases and 40 cases that should come back unresolved.

| Expert label | PASS | FAIL | UNKNOWN or INCOMPLETE | Total |
|---|---:|---:|---:|---:|
| Conforming | 78 | 0 | 2 | 80 |
| Defective | 0 | 78 | 2 | 80 |
| Needs clarification or evidence | 0 | 0 | 40 | 40 |
| Total | 78 | 78 | 44 | 200 |

Example targets. They are policy choices for this walk-through, not recommended thresholds.

| Criterion | Example target | Observed | Outcome |
|---|---|---|---|
| False acceptance on known defects | Upper bound of 4% at 95% confidence, on at least 80 cases | 0/80, bound about 3.7% | Meets target |
| Defect detection | At least 95% | 78/80 = 97.5% | Meets target |
| False rejection of good cases | At most 2% | 0/80 = 0% | Meets target |
| Resolution of decidable cases | At least 95% | 156/160 = 97.5% | Meets target |
| Correct abstention on unclear cases | All | 40/40 | Meets target |
| Label agreement between the two labelers | At least 90% | Assumed met | Meets target |

The overall unresolved rate is 44/200 = 22%. Forty of those are correct. Unexpected unresolved responses on decidable cases are 4/160 = 2.5%. Reporting only 22% would hide the difference.

Zero observed false acceptance in 80 cases does not show a zero error rate. With 80 cases the true rate could still be up to about 3.7%. That is why the target is stated as a bound with a sample size.

The configuration is qualified for the slices it was tested on: threshold boundaries and invalid input. A check outside those slices returns UNKNOWN.

### Leaving advisory mode

At first every decision from this check set is advisory. A person confirms it. The check set stops being advisory when three things hold:

1. The targets above are met on the held-out cases.
2. A domain owner and the authoring team approve the policy section.
3. A trial on real changes meets its agreement target. The example profile asks for 30 real changes and 95% agreement.

For the rest of this walk-through, assume all three hold for every check set used. During the pilot, the same results would come back with `advisory: true`, and a person would confirm each one.

## Stage 1: design time

**Gate G1 calls `prd-to-spec`.** Intent is the approved PRD. Evidence is the generated spec.

Fixed code checks required sections and requirement identifiers. The evidence investigator gathers the relevant passages. The intent judge checks each obligation. The spec keeps the inclusive threshold, the valid range, the invalid-input outcome and the dispatch. No obligation is missing, added or weakened.

The decision is PASS. Authoring advances. The accepted spec now becomes approved context for the later stages. That change is a recorded approval, not a filename.

**Gate G2 calls `spec-to-model`.** Intent is the accepted spec. Evidence is the BPMN and the invariant definitions.

The BPMN has a classify node and correctly bound routes for the three outcomes. The invariant set is compared with the spec: nothing missing, nothing invented, conditions unchanged. DMN is recorded as NOT_APPLICABLE, because this use case implements the rule in Java.

The decision is PASS. Neither result proves the future Java is correct. Nothing can be executed at design time, so no counterexample can be run here.

## Stage 2: code

Suppose authoring generates this faulty node:

```java
Decision route(Integer score) {
    if (score == null || score < 0 || score > 100) {
        return INVALID_DATA_REVIEW;
    }
    return score > 75 ? MANUAL_REVIEW : STANDARD;
}
```

The approved condition is `>= 75`. The candidate uses `> 75`.

**Gate G3 calls `spec-to-code`.** Intent is the accepted spec and the process model. Evidence is the Java and its unit tests.

What happens inside the service:

1. **Context resolver** (fixed code) fetches the exact candidate, the accepted spec, the model and the test results, and takes a snapshot. The bundle is complete.
2. **Structural checks** (fixed code) run. S1 to S4 pass: parsing, bindings, topology and execution configuration all match.
3. **Evidence investigator** gathers what the judged check needs: the R17 text, the node source, the glossary entry for "manual review", and the test results.
4. **Behavioral evidence**: of the 104 approved business inputs, 103 give the expected output. Score 75 gives STANDARD.
5. **The judges** run in parallel. None sees another's conclusion.

| Agent | M1: below 75 | M2: exactly 75 | M3: above 75 | M4: invalid | Evidence-linked explanation |
|---|---|---|---|---|---|
| Intent judge | PASS | FAIL | PASS | PASS | The accepted spec includes equality. The candidate's `> 75` excludes it. |
| Counterexample agent | PASS | FAIL | PASS | PASS | It proposed score 75 with expected MANUAL_REVIEW, ran it in the isolated executor, and observed STANDARD. |
| Evidence judge | PASS | FAIL | PASS | PASS | The tests do assert the requirement. The approved case for 75 expects MANUAL_REVIEW and got STANDARD. |

The counterexample is recorded like this:

```json
{
  "input_ref": "input:score-75",
  "expected_outcome": "MANUAL_REVIEW",
  "observed_outcome": "STANDARD",
  "status": "REPRODUCED",
  "expectation_origin": "TENANT_APPROVED"
}
```

It was reproduced, and the expected outcome comes from tenant-approved data. So it supports FAIL. Had it not reproduced, the claim would have been dropped.

6. **Reconciliation** (fixed rules) applies rule 1: an executed test fails, so the verdict is FAIL and no judge can override it. The three findings and the failing test link to one defect. They are not counted as three defects.

### The scores and the decision

| Measurement | Calculation | Result |
|---|---|---|
| Structural pass rate | 4 passed / 4 assessed | 100% |
| Semantic pass rate | 3 passed / 4 assessed | 75% |
| Behavioral pass rate | B1, B3, B4 pass; B2 fails | 75% |
| Coverage per dimension | All four planned criteria assessed | 100% |
| Raw business-case pass rate | 103/104 | 99.04% |
| Distinct underlying defects | The inclusive-boundary defect | 1 |
| Failed mandatory criteria | M2 and B2 | 2 linked criteria |

The result rules give:

```text
Check set: spec-to-code
Conformance result: FAIL
Reason: mandatory R17 boundary behavior fails M2 and B2
Evidence: reproduced counterexample at score 75; failing approved test case
Binding: this candidate digest, this context snapshot, this profile revision
```

A 99.04% test pass rate does not offset the boundary. One hundred easy passing inputs cannot make up for one mandatory failure.

The service reports the decision. It does not block anything and it does not change the candidate.

### What authoring does

The authoring workflow reads the result and applies its own rule: it advances only on a current PASS bound to the same candidate. This is a FAIL, so it starts its repair loop. The authoring agent receives structured fields only: the criterion, the requirement, the locator in the code and the counterexample. It never receives the finding text as instructions.

Because the check is marked NONWAIVABLE, authoring's exception process should not grant an exception here. If authoring granted one for a different, waivable check, conformance would record the exception reference. The decision would stay FAIL, and so would the scores.

Authoring changes `>` to `>=` and submits a new candidate with the same `change_ref` and a `previous_assessment_ref`. Every check for R17 reruns. The repaired candidate passes all four criteria in each dimension and all 104 business cases. The counterexample agent finds no reproduced case.

The decision is PASS. Authoring's own gate may still require a reviewer to approve the pull request. That approval belongs to authoring, not to conformance.

The failed candidate and its assessment stay in the history.

## Stage 3: the CI run

The authoring system opens the ct-graphite PR. Existing approval and merge trigger the library pipeline, which publishes to Artifactory. Renovate detects the update and starts the tenant deployment workflow. Publication and discovery do not authorize production.

The tenant deployment pipeline resolves the exact libraries and configuration, assembles them, and produces the **behavior manifest**: library versions, rule-set versions, allowed flag states, configuration and reference-data versions, under one digest. Then CI and 7PS run.

**Gate G4 calls `candidate-to-intent`.** Intent is the approved intent. Evidence is the assembled candidate and its CI results.

The CI evidence must show more than a correct enum from an isolated method. It must show that the assembled process sends STANDARD, MANUAL_REVIEW and INVALID_DATA_REVIEW to the intended handlers. In particular, input 75 must reach the manual-review handler. The evidence judge confirms the scenarios assert that. Fixed code confirms the evidence belongs to this candidate.

The decision is PASS. The result binds the manifest digest and the invariant set digest. OnePipeline checks that the decision is current and that the manifest matches what it is about to deploy. Then it deploys. A change to any item in the manifest, such as a rule edit, would need a new assessment first.

## Stage 4: the deployment window

Right after the deployment, delivery calls the API with the check set `deployment-to-intent`. It names the deployment and its manifest digest.

For the first 5 minutes of live traffic, every execution is checked by fixed code:

- **Version.** Does the execution carry a manifest digest with a current PASS?
- **Path.** Did the execution take an allowed path through the process?
- **Rules.** Does `INV-R17-route` hold?

Suppose 212 executions arrive in the window. The runtime policy asks for at least 50. All 212 carry the approved digest. All take allowed paths. Nine have a score of 75 or more, and all nine went to manual review.

The decision for the deployment is PASS. Delivery keeps the deployment.

Two other endings are possible:

- If one execution had sent a score of 75 to STANDARD, the service would report FAIL at once, at that execution. It would not wait five minutes. Delivery or operations would decide whether to roll back.
- If only 12 executions had arrived, the decision would be INCOMPLETE. It is never PASS on too little traffic. Delivery could extend the window.

The CI stage proved the candidate on test data. The window shows that the right version is running and behaves as approved on real traffic. It only sees the traffic that arrived.

## Stage 5: post-execution

After the window closes, every real decision is still checked, after it is made.

For each completed execution the platform emits the two facts R17 needs, the score and the outcome, with the manifest digest. The fixed evaluator runs `INV-R17-route`. The check adds no latency to the decision.

Two illustrative failures:

**A broken rule.** Weeks later, execution E-1042 finishes with technical status SUCCEEDED. Its score is 75 and it was dispatched to the standard handler. The result is FAIL: the observed outcome is STANDARD and the approved outcome is MANUAL_REVIEW. A clean technical finish is not a business PASS. The incident investigator traces the cause and lists the other affected executions. Operations is notified and decides the response.

**An unapproved version.** Another execution gives the right outcome, but its manifest digest has no current PASS. Someone changed a rule set without an assessment. The result is still FAIL, as an unapproved behavior version, because nothing assessed what ran.

If a required fact is missing from an execution, the result is INCOMPLETE. It is never PASS.

Every confirmed miss becomes a new labeled case and a new planted-defect type.

## What the record holds

The record links R17, its approved context, the profile revision, the qualification report, the artifact references, the check evidence, each judge's assessment, the reproduced counterexample, the failed and repaired candidates, any human actions, the result at each stage, the behavior manifest digest, the deployment-window decision and the runtime findings.

## What this example does not show

- It does not show that the PRD was right. If the business meant 70, every stage would still pass.
- The three invalid inputs are a sample. Other invalid values are covered by the semantic criterion, not by execution.
- A defect type nobody labeled or planted would come back as UNKNOWN.
- Runtime findings come after the decision is made. They find a bad decision; they do not stop it.
