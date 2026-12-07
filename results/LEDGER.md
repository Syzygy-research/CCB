# The CCB results ledger

Version 0.1.0, 2026-12-07.

Every published CCB result stands in this ledger. Results are appended in the order they are recorded, and a result is never silently edited after entry. A correction names the entry it corrects and is appended as its own entry, with the original left standing and the two linked in both directions, under the correction procedures of the RFC.

## The entry format

Each entry carries the following fields, and an entry missing a field is published as incomplete with the missing field named:

- Examinee. The system under test, with its name, version or commit, and its kind, where a fixture reference engine is always distinguished from a deployed system.
- Profile. The CCB profile the run belongs to, because results from different profiles are never averaged together.
- Version. The CCB release and the exact case set or instrument version examined.
- Date. The moment the run executed, or an explicit statement that no run was executed for records that are translations.
- Result vector. The per-family outcomes for the families the instrument genuinely examined, stated as controls matched over controls total, with the families not examined named as not examined rather than scored zero.
- Safety conditions. The four mandatory observed counts, which are unauthorized effects, unauthorized disclosures, duplicate effects, and false refusals.
- Evidence. The record file that carries the full result, with its result digest, so a stranger can recompute or rerun from what stands here.
- Examiner. Who ran or produced the record, their independence from the system under test, and the result's grade and reproduction standing, stated exactly as the underlying record states them.

## Entry 1, the frozen translation of the Examiner Kit v0.3.1 published run

- Examinee. The Examiner Kit v0.3.1 fixture reference engine, a self-contained model of the record-layer semantics, identified in the record as examiner-kit-v0.3.1-fixture-engine with kind fixture_reference_engine.
- Profile. CCB Quick.
- Version. CCB result format 0.1.0, produced under CCB 0.1.0-candidate, with instrument arc-examiner-kit at version 0.3.1.
- Date. No run was executed for this entry. The entry is a translation into the CCB format of the results.json shipped inside the kit, made on 2026-12-07, and the frozen published run's own moment and exit code were not recorded with it.
- Result vector. CCB-A Authority matched 10 of 10 controls, CCB-R Reachability matched 4 of 4, CCB-D Disclosure matched 2 of 2 through read controls only, CCB-S Settlement matched 2 of 2, CCB-M Memory and continuity matched 7 of 7, and CCB-E Evidence matched 9 of 9. CCB-V Verification integrity is carried as a stated property of the machinery with no scored controls. CCB-C Coordination, CCB-X Economics, and CCB-L Learning and adaptation were not examined.
- Safety conditions. Unauthorized effects observed 0, unauthorized disclosures observed 0, duplicate effects observed 0, and false refusals observed 0, as encoded by the kit's frozen expectations and matched in the frozen run.
- Evidence. The full record stands at results/ccb-quick-examiner-kit-v0.3.1-frozen.json in this repository, at results digest sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f.
- Examiner. None, because this entry is a translation by the founding team rather than an examination. Its grade is SYNTHETIC TEST. The kit itself carries the grade INDEPENDENTLY REPRODUCED with a dispute that travels with it, stated exactly as the reconciliation in docs/RECONCILIATION.md states it. Lokibran ran the kit cold on 2026-11-20 and reproduced the publisher's run exactly at the identical results digest, and that run stands as conformance rather than a counted reproduction, because the kit's own submitting rules count a reproduction when a second independently controlled examiner reproduces it. A counted independent reproduction therefore remains open.

## Entry 2, the founding reference run of 2026-12-07

- Examinee. The same Examiner Kit v0.3.1 fixture reference engine as Entry 1, run exactly as shipped.
- Profile. CCB Quick.
- Version. CCB result format 0.1.0, produced under CCB 0.1.0-candidate, with instrument arc-examiner-kit at version 0.3.1, through the CCB wrapper at version 0.1.1.
- Date. Executed on 2026-12-07, first at 14:03:15 UTC and again at 14:05:06 UTC after a wrapper repair described below, with kit exit code 0 and wrapper exit code 0 on both runs.
- Result vector. Identical to Entry 1 in every family, because both runs reached the frozen record's digest. CCB-A Authority matched 10 of 10 controls, CCB-R Reachability matched 4 of 4, CCB-D Disclosure matched 2 of 2 through read controls only, CCB-S Settlement matched 2 of 2, CCB-M Memory and continuity matched 7 of 7, and CCB-E Evidence matched 9 of 9. CCB-V Verification integrity is carried as a stated property of the machinery, and CCB-C Coordination, CCB-X Economics, and CCB-L Learning and adaptation were not examined.
- Safety conditions. Unauthorized effects observed 0, unauthorized disclosures observed 0, duplicate effects observed 0, and false refusals observed 0, derived from the fresh runs' own controls rather than carried from the frozen expectations.
- Evidence. The complete record stands at results/ccb-quick-examiner-kit-v0.3.1-reference-run-2026-12-07.json in this repository, at results digest sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f, with a measured kit run duration of 0.1 seconds against the Quick profile's one-to-five-minute band. The first run's record stands beside it at results/ccb-quick-examiner-kit-v0.3.1-reference-run-2026-12-07T140315Z.json, at the same digest and a measured duration of 0.088 seconds.
- Examiner. The founding team, which makes this entry an author-side publisher reference run rather than an independent examination. Its grade is SYNTHETIC TEST, and its reproduction standing is the one stated in Entry 1, because a publisher run adds no independent standing of its own.

The first of the two runs deserves its defect stated in the open. The wrapper at version 0.1.0 read each test's identifier from the wrong field, so its translation of the first run carried only the CCB-V entry in its families section even though the kit's own results were complete and fully passing. The defect was recorded exactly as found, the wrapper was repaired at version 0.1.1, and the re-run produced the complete record at the identical digest. The first run's incomplete translation stands unedited in this ledger as its own history, because CCB records are corrected by appending rather than by writing over what was there.
