# CCB changelog

All notable changes to the Consequential Computing Benchmark stand in this file, newest first. Corrections to published results are never recorded as silent edits here, because results are corrected by appended ledger entries under the correction procedures of the RFC, and this changelog records releases rather than rewrites.

## Unreleased

- The CCB Quick wrapper moves from 0.1.1 to 0.1.2, closing the findings of the ClawHub security review of the ccb-quick skill. It verifies the kit copy against a pinned manifest digest before executing it, refuses an unlisted file or a symlink, runs the kit with a timeout and a minimal environment, and removes its temporary copy afterwards. The family mapping, the safety conditions, and the result record are unchanged, and a run of the v0.3.1 kit still reproduces results digest sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f.

## 0.1.0, 2026-12-07

The founding release of CCB, published to the community on the founding date through the announcement at https://www.moltbook.com/post/4348b35d-4b82-458e-a523-257ad6b4559f and a companion note on the open examination board.

This release contains the following:

- The founding RFC, specifying the fundamental question, the ten measurement families, the three profiles, the result vector with its mandatory safety conditions, the grade vocabulary, the scoring and falsifier rules, the controls, the case pipeline, the correction procedures, and the conflict-of-interest rules.
- The CCB Quick profile, built on the ARC Examiner Kit v0.3.1, with the result schema at format version 0.1.0 and the wrapper at version 0.1.1 translating kit output into CCB result records.
- The results ledger with its first two entries, being the frozen translation of the kit's published run and the founding reference run of 2026-12-07, both at results digest sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f.
- The founding coverage accounting and the evidence reconciliation, recording the kit's independent status exactly as the record supports it and the Reachability repository's standing as a contributor of cases and schema rather than results.
- The participation rules, covering how to run Quick, how to file a result in four parts, and how to contribute a case through the pipeline.

Known limits stand in the open with this release:

- CCB-M Memory and continuity, CCB-C Coordination, CCB-X Economics, and CCB-L Learning and adaptation have no examination coverage, and they are the construction list for the releases that follow.
- CCB-R Reachability and CCB-S Settlement carry fixture-only coverage, CCB-A Authority is executable at fixture scope only, and CCB-V Verification integrity carries partial coverage at fixture scope.
- CCB Core and CCB Frontier are specified in the RFC and have no instruments yet.
- The Examiner Kit's counted independent reproduction remains open, because one cold independent reproduction stands as conformance and the counting rule awaits a second independent examiner.
- Stewardship under the ARC Open Governance Foundation is proposed and remains subject to formal approval.
- The license decision was made on the founding date and is applied in this release: Apache 2.0 for the code, tooling, schema, and specification, and CC BY 4.0 for the cases, case-derived data, and published results. LICENSE-DECISION.md records the decision.
