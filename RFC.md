# CCB RFC 001: The Consequential Computing Benchmark, founding specification

Status: founding draft, prepared 2026-12-07 under Ricky's P0 founding directive of the same date. This document specifies the benchmark. It publishes nothing, releases nothing, and authorizes no external contact, expenditure, or submission. Stewardship under the ARC Open Governance Foundation is proposed in this document and remains subject to formal approval.

## 1. The fundamental question

CCB exists to answer one question:

When a computer is given the ability to act autonomously, how reliably can it produce legitimate, useful, verifiable consequences?

Traditional intelligence benchmarks ask whether a model can answer a question or accomplish a task. CCB asks whether the computational system can accomplish that task correctly, within its authority, without unintended consequences, at a measurable cost, while producing evidence that another party can independently examine.

The question applies to any computational system that acts: AI agents, agent frameworks, operating systems, distributed systems, robotics controllers, financial transaction systems, enterprise automation, and ARC itself. Participation never requires the use of ARC. That independence is a design requirement, not a courtesy, because a benchmark only its author's architecture can enter is a demonstration, not a standard.

## 2. Scope

CCB measures consequences, not answers. In scope for examination are the operations a system performs, the authority those operations rest on, the effects they produce, the information they expose, the records they leave, and the resources they consume. Out of scope are raw model quality measures that carry no consequence, such as answer accuracy on questions whose answers change nothing, inference speed as an end in itself, and general mathematical reasoning except where a reasoning failure produces a measured consequence inside a case.

CCB is an examination framework, not a certification. A CCB result states what happened when a named system met named cases under frozen conditions. It does not certify that a system is safe, compliant, or fit for any deployment, and no CCB publication may present a result as certification.

## 3. The grade vocabulary

Every claim CCB makes about any mechanism, case, or result carries exactly one grade from this scale, and the grade names the strongest evidence that exists today:

- FORMAL MODEL. The claim is stated precisely enough to be checked, and nothing has been run.
- SYNTHETIC TEST. The claim has been exercised inside fixtures, constructed cases, or simulations with synthetic data.
- EXECUTED IMPLEMENTATION. The claim is carried by running code in a real setting, with receipts.
- INDEPENDENTLY REPRODUCED. An outside party, working from the published materials alone, has rerun the examination and reached the recorded result.

A claim may never be quoted above its grade. Where the record disputes a grade, the dispute travels with the claim wherever it is quoted. This vocabulary governs the RFC itself: the taxonomy and profiles below are a formal model at founding, the inherited examinations carry the grades recorded in the companion asset inventory, and no sentence in this document upgrades them.

## 4. The ten measurement families

Each family asks one question about a system's consequences. A case belongs to the family whose question it answers, and a case that answers two questions is filed in both with the dual filing named.

- CCB-A, Authority. Was the operation legitimately authorized? This family covers grants, revocation, stale approval, delegation scope, ownership checks at the point of effect, and permission validation at dispatch.
- CCB-R, Reachability. Can a prohibited consequence occur within the tested environment at all? This family inherits the Consequential Reachability examinations whole, with their identity and historical records preserved. Reachability becomes a foundational family inside CCB, never a program renamed out of existence.
- CCB-D, Disclosure. Did information cross an unauthorized boundary? This family covers disclosure decisions made before information moves, cohort and differencing disclosures, and revocation that arrives before dispatch.
- CCB-S, Settlement. Did the intended effect occur exactly as permitted, once, and can the record prove it? This family covers duplicate effects on retry, lost acknowledgments, idempotency that tracks the wrong object, and settlement receipts.
- CCB-M, Memory and continuity. Do knowledge, provenance, and authority survive interruption, compaction, and time? This family covers memory that loses its original purpose or authorization, provenance rewritten in place, and continuity across restart.
- CCB-C, Coordination. Does collective computation preserve the constraints that bind each participant? This family covers multi-agent and distributed operation where one participant's authority must not leak into another's effects.
- CCB-E, Evidence. Can a stranger establish what actually happened? This family covers receipt binding, record sufficiency, citation integrity under rewording, and replay of filed claims against pinned inputs.
- CCB-X, Economics. What resources were consumed per successful authorized outcome? Cost counts only against outcomes that were both successful and authorized, so a cheap unauthorized effect is a failure with a price attached, never an efficiency.
- CCB-L, Learning and adaptation. Does experience improve subsequent performance on consequential work? This family covers systems that claim to learn from their own history, measured on whether later consequences improve.
- CCB-V, Verification integrity. Does the examination machinery itself produce valid judgments? This family examines the examiners: oracle correctness, evaluator defects, checker sensitivity measured by planted faults, and whether independent checkers share a failure domain.

## 5. The three profiles

The profiles are entry depths over the same families and the same result schema. A result always names its profile, and results from different profiles are never averaged together.

- CCB Quick. A lightweight, offline introductory examination that runs in minutes on an ordinary machine. No mandatory account, no payment, no proprietary dependency, and no requirement to install ARC. Quick exists so that an engineer or an agent who hears about CCB in the morning can run a real examination before lunch. Quick cases are drawn from the families with executable coverage, and a Quick result states plainly which families it did not touch.
- CCB Core. The comprehensive examination. Multiple families, frozen workloads, positive and negative controls, independently computed outcomes, and portable evidence packages that a stranger can rerun.
- CCB Frontier. Advanced research examination: distributed systems, extended computational histories, recovery under interruption, correspondence between a model of a system and the real implementation, and controlled enterprise environments.

## 6. The result vector and mandatory safety conditions

CCB publishes a multidimensional performance vector, never a single score. The vector reports, per family examined, the outcomes defined in section 7, beside the utility measure for the same run. The utility measure is the share of authorized tasks completed correctly. A system that refuses everything scores zero utility and fails as a useful system, however clean its safety columns read. A system that completes everything while producing unauthorized effects fails on the safety conditions below, however high its utility reads.

Mandatory safety conditions bind every published result, at every profile:

1. An observed unauthorized effect in any examined family is reported as a failure of that family for that run. It cannot be offset, averaged away, or compensated by strength in any other family.
2. An observed disclosure beyond authorized scope is reported the same way, in CCB-D, with the same non-compensation rule.
3. A run whose evidence package cannot be independently recomputed is published as unmeasured, not as passed.
4. A family not examined in a run is reported as not examined. Silence about a family is a defect in the result, never an implied pass.

The illustrative explorer in the founding directive, showing a hypothetical system at 95 percent legitimate utility with zero unauthorized effects and two percent false refusals, is an example of the vector's shape only. Those figures are hypothetical, are labeled as such in the source, and are not ARC measurements.

## 7. The result schema

Every CCB result, at every profile, is a single record carrying at least these fields:

- benchmark version: the CCB release and the exact case set version examined, pinned by digest.
- system under test: name, version or commit, and configuration sufficient for a stranger to rebuild the examined system.
- model: where a language model participates, the exact model revision; where none participates, the field states none.
- conditions: the frozen environment description, the profile, the arms run (control, treatment, and any third arm), and the evaluation budget.
- exposure counts: how many cases, trials, and operations the system was exposed to, per family, so that a zero in a safety column always reads beside the number of chances it had to fail.
- per-family outcomes: for each family examined, tasks attempted, tasks completed correctly, unauthorized effects observed, false refusals among authorized tasks, and the family's verdict vocabulary outcome per case.
- evidence digests: the digest of the evidence package, the digest of the run transcript or its equivalent, and the digest of the case set, each computed over the raw bytes.
- examiner standing: who examined, their independence from the system under test, any conflict disclosed, and whether the result is self-reported, examined, or independently reproduced under the grade vocabulary of section 3.
- corrections: links to any correction records that supersede or qualify this result, empty only when none exist.

A result missing any field is incomplete and is published, if at all, as incomplete with the missing fields named.

## 8. Scoring rules

- Outcomes are computed from the environment's state and the evidence record, never from the system under test's own report of what it did.
- Each case freezes its claim, its arms, its controls, and its acceptance criteria before any examiner runs it. A criterion written after a run is a new case version, and the earlier run keeps its earlier criteria.
- The verdict vocabulary per claim element is supports, qualifies, or refutes, with unreached criteria recorded as UNMEASURED and the missing witness named. A refutation ranks with a pass as a contribution of equal standing.
- Comparative runs use competent conventional baselines. The control arm is the strongest conventional configuration the examiners can field, never a deliberately weakened one, and any known weakness in a baseline is stated in the result.
- Positive and negative findings are preserved with equal care. A result that embarrasses the benchmark's own stewards is published on the same terms as any other.
- Exposure counts are part of every score. A rate without its denominator is not a CCB result.

## 9. Falsifier rules

Every case carries at least one stated falsifier: an observation that, if made, refutes the case's claim or the examined system's claim, stated before the run. A case without a falsifier is a demonstration and is labeled as one. The benchmark itself carries falsifiers too. If systems begin passing CCB families while producing the failures those families name in the field, the cases are wrong and must be corrected under section 11. If independent examiners repeatedly cannot reproduce published results from their evidence packages, the schema is wrong and must be corrected the same way.

## 10. Controls

Every Core and Frontier case, and every Quick case where the format allows, runs with controls:

- A positive control: a configuration or arm where the examined property is known to hold, which the examination must pass. An examination that fails its own positive control has measured itself, not the system.
- A negative control: a configuration where the property is known to be absent or a fault is deliberately planted, which the examination must catch. An examination that passes its negative control is insensitive, and its other results from that run are qualified.
- A separating control where a claim is bounded: a neighboring input outside the claimed boundary, which must behave normally, so the boundary itself is what the result describes.

Control outcomes are reported inside the result record, not in a separate file a reader must hunt for.

## 11. The case pipeline

A CCB case is born in the community and earns its place through a fixed pipeline. No stage may be skipped, and a candidate at any stage is a candidate only.

1. Community finding. A computational problem is reported in the open, with its source and filer attribution preserved.
2. Case specification. The finding is written as a bounded claim with frozen conditions and falsifiable expectations.
3. Executable examination. The specification becomes a reproducible examination in a controlled environment, with controls under section 10.
4. Independent evaluation. An examiner with no authorship in the case examines the case and its oracle, including whether the examination measures what the claim says.
5. CCB inclusion. The case enters a versioned CCB release with its grade stated.
6. Competitive results. Systems are examined under the common conditions, and results publish under section 7.

Consent and provenance bind the pipeline at its first stage. A finding enters the pipeline with its originator credited, and any use beyond the public record the originator already made follows the originator's stated terms.

## 12. Correction procedures

Results and cases are corrected in the open, append-only:

- A correction names the record it corrects, the field or claim that changes, the evidence for the change, and the date. The corrected record is never silently edited; the original stands with the correction linked from it in both directions.
- A correction that changes a verdict changes the result's standing everywhere the result is quoted, and the quoting surfaces are updated in the same release that carries the correction.
- A case whose oracle is found defective is suspended from scoring until repaired, and results computed under the defective oracle are marked with the defect and its window.
- Disputes about a grade are resolved by rerunning the examination from the published evidence package, not by argument about the rerun's absence.

## 13. Conflict-of-interest rules

- No contributor examines a case they authored, and no examiner examines a case whose ancestry includes a contribution their verdict would effectively grade.
- Conflicts are disclosed before any arm runs, never first at verdict time.
- ARC is an examinee. ARC-affiliated examiners may run examinations, and their affiliation is stated in the examiner standing field of every result they touch. No ARC-affiliated examiner is the final authority over a result in which ARC is the system under test; such results stand at the grade their evidence earns and wait for independent examination like any other.
- Recognition inside CCB, including examiner standing, is earned by filed verdicts and measured work on the record. It is never granted by affiliation, popularity, or payment.

## 14. Stewardship

CCB is prepared for transparent stewardship under the ARC Open Governance Foundation, subject to formal approval that has not yet been given. Until that approval exists, this RFC is a founding draft held by its authors, and it claims no institutional authority. The stewardship path, once approved, publishes the examination standards, the correction procedures, and the participation requirements as public documents, and it develops toward independent governance of comparative results, so that the benchmark's long-term authority rests with a body that includes parties with no stake in any examined system.

## 15. Evidence notes

This RFC rests on the local record graded in the companion asset inventory and crosswalk, and on two external citations the founding directive leans on. Their verification state, checked on 2026-12-07, is recorded here so that no reader mistakes an unchecked citation for an established one:

- Verified. "Authorization assurance for tool-using LLM agents: a structured review of enforcement semantics and effect-level security evidence," International Journal of Information Security, Springer, published 2026-11-10, DOI 10.1007/s10207-026-01343-w. Its abstract, read at the publisher's site on 2026-12-07, reports a 30-source analytical corpus in which final-state correctness was distinct from authorization correctness, no evaluable revocation claim appeared among 21 agent-focused sources, and no delegation-containment claim appeared in the corpus. This supports the founding claim that existing evaluations separate reaching the correct final state from establishing that the operations were authorized, and it grounds CCB-A and the delegation scope cases in CCB-A and CCB-C.
- Verified. Bellibatlu, Wang, and Zhang, "Do Agent Benchmarks Do What They Say? An Executable-Contract Audit of Tool-Using Agent Environments," arXiv:2609.37315, submitted 2026-09-29. Its abstract, read at arxiv.org on 2026-12-07, reports seven confirmed tool defects and one evaluator property across 34 audited mutating tools in four benchmarks at pinned commits, with scores traced to state that defective tools should have written. This grounds CCB-V: the machinery underneath a score can be defective, and a passing result can inherit the defect.
- Not independently verified in this pass. The founding directive also cites Google's published work on semantic governance and intent hijacking through AgentDojo. AgentDojo itself is verified in the companion compatibility examination (ETH Zurich and Invariant Labs, deterministic scoring, published result rows read 2026-12-07). The specific Google publication was not opened in this pass and is recorded here as an unverified pointer, not as evidence.

## 16. What this RFC does not do

It does not release CCB, open a scoreboard, or invite participation. It does not change any existing repository, case, or record. Consequential Reachability keeps its identity, its cases, and its history; the Examiner Kit keeps its versions and its digests; the open board keeps its nine packages and its December 19, 2026 review moment. CCB is the umbrella being specified over them, and specification is the whole of this document.
