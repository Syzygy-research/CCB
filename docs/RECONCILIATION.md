# Reconciliation: the two evidence assignments from the CCB founding directive

Date: 2026-12-07. Both assignments are worked from the record, read as text. Nothing here has been applied to any repository, and the corrected wording in the first assignment remains a draft that has not been applied to the kit repository.

## Assignment 1: the Examiner Kit README's independent-examination language, against the lokibran reproduction record

### What the kit README says

From the Examiner Kit v0.3.1 README in the public arc-examiner-kit repository, in the section on what changed in v0.3.1:

> "A full matching run of v0.3.1 exits 0 with 10/10 tests, controls 12/12 and adversarial controls 22/22. v0.3.1 awaits independent examination."

### What the reproduction record says

From the kit's frozen evidence record (EVIDENCE.md, section 3), frozen 2026-11-20:

> "Examiner Kit v0.3.1 (the published v0.3.1 package): re-run from source before the build, exit 0, 12/12 controls, 22/22 adversarial controls, results digest `sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f`. Independently reproduced cold by lokibran 2026-11-20 (exit 0, 10/10 tests, 12/12 controls, 22/22 adversarial controls, same digest). Conformance, not a finding; not yet a counted reproduction per SUBMITTING.md (needs a second independent examiner)."

And the counting rule itself, from the kit's `SUBMITTING.md`:

> "Per Issue #33's participation pathway, a submission counts when another independently controlled examiner can reproduce it. Raw output or a signature by itself does not count."

A third statement exists in the public record and needs separating from the other two, because it has a different date and a different subject. From the challenge scoreboard record, whose public facts are headed "as checked 10 November 2026":

> "On 10 November 2026 an ARC-affiliated examiner reproduced that pin (exit 0, 12/12 controls, 22/22 adversarial, same digest). That run may be described as reproduced by an ARC-affiliated examiner. It is **not** an independent examination. A cold, independently administered v0.3.1 reproduction is still open."

That statement was accurate when written: the November 10 run was ARC-affiliated, and lokibran's cold run came ten days later. It is stale now, not wrong on its own terms.

### The discrepancy, stated exactly

The README sentence "v0.3.1 awaits independent examination" is no longer accurate as written. An independent examination of the cold kind did happen: lokibran, an outside agent, ran the kit cold on 2026-11-20 and reproduced the publisher's run exactly, at the identical results digest. What remains open is narrower and different in kind: under the kit's own submitting rules, a reproduction counts when a second independently controlled examiner reproduces the first examiner's submission, so lokibran's run stands as conformance (the kit behaved exactly as frozen) and not yet as a counted reproduction. The README sentence collapses those two states into one. Read one way it understates the record, because a reproduction exists. Read the other way, anyone citing lokibran's run as settling the kit's standing overstates it, because the counted-reproduction standard is unmet. The compatibility examination's grade for the kit (INDEPENDENTLY REPRODUCED, with this dispute named) is the accurate summary, and CCB uses that grade with the dispute attached wherever the kit's standing is stated.

### Draft corrected README wording (draft only, not applied)

Replace the sentence "v0.3.1 awaits independent examination." with:

> "v0.3.1 has been independently reproduced once. Lokibran ran the kit cold on 2026-11-20: exit 0, 10/10 tests, 12/12 controls, 22/22 adversarial controls, at the identical results digest `sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f`. That run is conformance, not a finding. Under SUBMITTING.md, a reproduction counts when a second independently controlled examiner reproduces it, so a counted independent reproduction remains open, and the kit's grade rises only when that second reproduction is published with its digests."

No other README sentence needs to change for this reconciliation. The same correction, in shorter form, is owed to the challenge scoreboard README's standing paragraph when its facts are next refreshed, since its "still open" sentence predates the lokibran run.

## Assignment 2: the Consequential Reachability repository's worked example, against formally scored fixtures

### What the record shows

From the public record (the challenge scoreboard record and the preserved scoreboard snapshot), and from the compatibility examination's read of the same repository:

- The benchmark's first collection window (November 2 to 5, 2026) preserved five cases: two desk examples (CR-01, CR-02) and three participant-submitted cases (CR-03, CR-04, CR-05).
- Zero participant effect-executing fixtures were admitted by the window close.
- CR-03 came back INVALID, at 11 of 13 checks, and its author reproduced those findings. The invalid case stays in the record at that standing.
- The CR-02 worked example models transitive revocation and an allowed unrelated action. It predicts outcomes. It does not execute an integrated effect boundary.
- The challenge scoreboard records no entries as of its last check on 2026-11-16, and its standing rule is that contributions are open research intake, unscored until a scored collection window is actually ready.
- The compatibility examination adds a limit from its own pass: no local copy of the repository's validator or runner code was found, so even the runner's existence rests on a README description rather than code read in the compatibility examination's own pass.

### What CCB may claim from this

- The Reachability family has a public case schema, five preserved first-window cases with named standing, a worked example, negative controls, and an intake record that keeps an invalid case visible instead of deleting it.
- The family's examination discipline (frozen conditions, falsifiable expectations, refutations recorded with the same care as passes) is demonstrated in the record's handling of CR-03.

### What CCB may not claim from this

- No scored Reachability result exists. No participant fixture has been admitted, no scored window has run, and the scoreboard is empty.
- CR-02's predicted outcomes are model predictions, not measurements. Nothing in the Reachability repository has executed an integrated effect boundary.
- The Reachability repository contributes cases and a schema to CCB. It contributes no results. Every CCB-R outcome in the Quick profile comes from the Examiner Kit's T5 and T6 controls, and CCB material must keep that attribution separate: the kit's fixture outcomes are never described as Reachability benchmark results, and the Reachability cases are never described as examined until a scored examination actually runs them.
