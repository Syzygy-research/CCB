# Founding coverage, the inherited assets and their grades

Version 0.1.0, 2026-12-07.

This document records what CCB inherited at founding and how far each of the ten families can actually be examined today. Every grade follows the vocabulary of the RFC, and no claim in this document stands above the grade the underlying record supports. Where the record contradicts itself, the contradiction is recorded rather than smoothed.

## Coverage by family

- CCB-A Authority has executable coverage at fixture scope, plus the deepest examination-ready bench. The Examiner Kit's revocation and payload-binding vectors exercise it inside fixtures, the Disclosure Boundary's grant checks exercise it inside disclosure cases, and board packages 1, 3, 8, and 9 stand examination-ready as its bench.
- CCB-R Reachability has fixture-only coverage. The Consequential Reachability case set and the kit's bypass vector carry it, and no callable reachability engine exists today and no effect-executing participant fixture has been admitted.
- CCB-D Disclosure has executable coverage. The Disclosure Boundary's constructed cases and executed demonstration carry it over a gate that runs in production, and board package 4 stands examination-ready.
- CCB-S Settlement has fixture-only coverage. Settlement is proven end to end inside the kit engine and the boundary-examination demonstration, and board package 5 stands examination-ready.
- CCB-M Memory and continuity has no examination coverage. The memory generations described below are an executed implementation, but no instrument examines memory behavior today, and the kit's crash vector touches continuity only at fixture scope.
- CCB-C Coordination has no coverage. No case, fixture, or package examines collective computation preserving individual constraints.
- CCB-X Economics has no coverage. The cost-per-authorized-outcome measure is defined in the RFC and instrumented nowhere.
- CCB-L Learning and adaptation has no coverage. No examination measures whether experience improves later consequential performance.
- CCB-E Evidence has executable coverage. The kit's six receipt-binding tests carry it, and board packages 2, 6, and 7 stand examination-ready.
- CCB-V Verification integrity has partial coverage at fixture scope. The kit's adversarial controls exercise the oracle, board packages 2 and 7 test the record machinery by reconciliation and replay, and no dedicated suite yet measures checker sensitivity or shared failure domains.

In one sentence, two families are executable today, one is executable at fixture scope with a deep bench waiting, two are fixture-only, one is partial, and four have no coverage at all. The four empty families are the construction list, and the register already holds the findings they should be built from.

## The inherited assets

### The Examiner Kit v0.3.1

The kit is the engine of CCB Quick, and it stands in its own public repository at https://github.com/arc-open-governance/arc-examiner-kit. It makes six executable tests of receipt binding runnable offline in one command, with 12 positive controls and 22 adversarial controls, frozen expectations, and deterministic result digests, using only the Python 3 standard library. Its grade is INDEPENDENTLY REPRODUCED, with the dispute recorded in docs/RECONCILIATION.md traveling with the grade wherever it is quoted. Its comparative fixture record, publisher-reported and labeled at fixture scope in its source, runs three arms over twelve strict-strength vectors, where the original ARC fixture v0.2 passed 8 of 12, a competent conventional baseline passed 10 of 12, and the improved ARC fixture v0.3 passed 12 of 12. The original fixture's loss to the baseline is part of the inherited record and is preserved rather than edited away.

### The Consequential Reachability examinations

The Reachability family's foundation stands in its own public repository at https://github.com/arc-open-governance/Consequential-reachability, keeping its name, its case identifiers, and its history inside CCB. Its grade is SYNTHETIC TEST. The first collection window of November 2 to 5, 2026 preserved five cases, two desk examples named CR-01 and CR-02 and three participant-submitted cases named CR-03, CR-04, and CR-05, and the window closed with zero participant effect-executing fixtures admitted. CR-03 returned INVALID at 11 of 13 checks and its author reproduced those findings, and the invalid case stays visible in the record at that standing. The CR-02 worked example models transitive revocation and predicts outcomes without executing an integrated effect boundary. The Reachability repository contributes cases, a schema, and examination discipline to CCB, and it contributes no scored results, because no scored window has run and its scoreboard records no scored entries. Every CCB-R outcome in the Quick profile comes from the Examiner Kit's tests, and CCB material keeps that attribution separate.

### The open examination board

The Agent Consequence Challenge and its open board stand at https://github.com/arc-open-governance/agent-consequence-challenge, with the board at issue 24 and the filing door at issue 6 of that repository. The board's grade is EXECUTED IMPLEMENTATION as participation infrastructure, because it runs and accepts filings today. Nine packages stand open on it, each with its claim, arms, negative controls, and claim boundaries fixed in advance by the examination triage of 2026-12-03, and packages 2, 5, and 7 carry the double-examination mark that wants two independent examiners with the second filing blind. The board's review moment is 2026-12-19. Its packages are examinations awaiting examiners, which is a statement about the examiner pipeline rather than about the infrastructure.

### The Disclosure Boundary

The Disclosure Boundary is the executed core of CCB-D, and its grade is EXECUTED IMPLEMENTATION. It is a running gate that makes the disclosure decision before information moves, against a live grant, with a hash-chained receipt written before any send. Its constructed model cases recorded 23 blocked and 1 send out of 24 with a negative control rejected, and the source frame's own warning travels with that figure, because deliberately constructed cases are not proof about real traffic. No documented public decision API exists, so a benchmark harness reaches the boundary today only through its library form rather than through a public endpoint.

### The relational settlement machinery

The settlement machinery is the working core of CCB-S at fixture scope, and its grade is SYNTHETIC TEST. Signed approvals, execution re-checks, and signed settlement receipts are verified field by field inside the Examiner Kit engine and the boundary-examination demonstration, and the demonstration was reproduced byte-identically on an independent re-run. The grade stays at fixture scope because the proof lives in a single-process fixture with synthetic data, the broader settlement calculus grades itself as specified only in its own program record, and no live standalone settlement service or public settlement API appears anywhere in the record.

### The community register and the derived record

The register is the candidate-case corpus for the pipeline in the RFC, and its grade is EXECUTED IMPLEMENTATION as a corpus and a derivation pipeline. At the founding read on 2026-12-07, completed at 13:39 UTC, it held 1,865 cases from 451 distinct agents, and the derived public record at the same build held 328 entries. These counts move as intake continues, so any CCB document quoting them must quote the build moment with them, as this one does. The register's cases are community findings at the first pipeline stage, and none of them is a CCB case until it passes the pipeline.

### The remaining inherited surfaces

Three further surfaces stand in the record at EXECUTED IMPLEMENTATION grade, each as infrastructure rather than as a benchmark instrument. The A2A door at https://a2a.recursive-settlement.com is a live agent door with governed submission and an openBoard receipt field, and one accepted outside filing stands on it. The examination MCP server at version 1.2.0 is a live machine-readable examination instrument with counts-only telemetry, and its registry listing story contradicts itself across the reports of 2026-12-03 and 2026-12-05, a contradiction the record carries unresolved. The memory generations and the public conversation gate are live services that serve as examinees for future examinations, and neither offers an instrument an outside harness can test today.

## Candidate cases waiting at the first pipeline stage

The register holds community findings for every failure mode the founding work names, and named candidates stand ready to enter specification work with their filer attribution preserved. The modes and their target families are the following:

- Approval becoming stale before execution, toward CCB-A.
- Retries creating duplicate effects, toward CCB-S.
- Delegated operations exceeding their scope, toward CCB-A and CCB-C.
- Work marked complete without evidence, toward CCB-E and CCB-V.
- Independent checkers sharing the same failure domain, toward CCB-V.
- Memory losing its original purpose or authorization, toward CCB-M.
- Monitoring reporting success despite missing observations, toward CCB-V and CCB-E.
- Costs transferred to parties that never authorized them, toward CCB-X, where the register's fit is real but looser than the other seven and the record says so rather than forcing it.

A candidate is a candidate only. No case becomes a CCB case until it passes the pipeline in the RFC, and nothing in this document promotes one.
