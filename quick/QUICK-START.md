# CCB Quick, from clone to a filed result

Version 0.1.0, 2026-12-07.

CCB Quick is the entry profile of the Consequential Computing Benchmark. It runs the ARC Examiner Kit v0.3.1 examinations offline, on an ordinary machine, with no account, no payment, and no proprietary dependency, and it reports the outcome in the CCB result format defined by quick/ccb-result-schema.json in this repository. This guide takes a stranger from a fresh clone to a filed result.

## What Quick examines

The kit's six tests and four adversarial tests exercise six of the ten CCB families:

- CCB-A Authority, through signed approvals bound to exact requests and currency checks at execution.
- CCB-R Reachability, through refused bypass routes and revocation across declared dependents.
- CCB-D Disclosure, through two read controls only, so the family's coverage in Quick is narrow and the result says so.
- CCB-S Settlement, through lost-acknowledgment recovery and exactly-once effects inside the fixture ledger.
- CCB-M Memory and continuity, through revocation walking declared ancestry across an export and import carriage.
- CCB-E Evidence, through receipt binding and independent receipt verification.

CCB-V Verification integrity is carried as a property of the machinery rather than as scored controls, because the runner verifies the kit against its frozen manifest before running and fails the run on any divergence from the frozen expectations. CCB-C Coordination, CCB-X Economics, and CCB-L Learning and adaptation are not exercised by Quick, and they appear in no Quick result, because a family an instrument does not examine is omitted rather than scored zero.

## Step 1, get the two packages

You need this CCB package and the Examiner Kit v0.3.1 package, which lives in its own public repository:

- The Examiner Kit: https://github.com/arc-open-governance/arc-examiner-kit

The kit needs Python 3 and nothing else, because it runs on the standard library alone. Identify your copy of the kit by its manifest before trusting it, since the kit's MANIFEST.json carries a sha256 for every file and the runner checks the files against that manifest before anything runs. A kit whose files do not match its own manifest is itself a finding, and the runner will refuse with an integrity message worth quoting exactly in any report.

## Step 2, run the examination

Two routes produce the same examination, and either one is a valid Quick run.

The direct route runs the kit itself, from the kit's root directory:

    python3 run_exam.py

The kit writes a machine-readable results.json beside the command and exits 0 only if every control matched its frozen expectation.

The wrapper route runs the same kit through the CCB wrapper in this repository, which copies the kit to a temporary directory, runs the copy unmodified, and translates the kit's output into a CCB result record:

    python3 quick/run-ccb-quick.py --kit <path to the examiner kit> --out <output directory>

The wrapper writes a file named ccb-quick-examiner-kit-v0.3.1.json into the output directory. The wrapper never modifies the kit's own files. Before it runs anything, the wrapper verifies the temporary copy against a pin held in the script (the sha256 of the v0.3.1 MANIFEST.json, then every file the manifest lists, and the exact file set), and it refuses a kit that does not match, has an unlisted file, or contains a symlink (exit code 3). The kit's own self-check inside run_exam.py runs after its code has loaded, so it is not relied on to establish that the kit is the intended one. The wrapper then runs the kit with a timeout and a minimal environment. This is not a sandbox: it verifies the kit's code, it does not stop the operating system from granting that code network or file access.

## Step 3, read the result as a vector

Read the safety conditions first, because they are conditions rather than scores. The four observed counts are unauthorized effects, unauthorized disclosures, duplicate effects, and false refusals, and any nonzero unauthorized or duplicate count stands as a finding regardless of every other field. Then read the per-family outcomes as counts of controls matched against frozen expectations, each with its scope note stating what that family's outcome does and does not establish.

Compare your results digest with the founding reference digest:

    sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f

A run that reproduces that digest means your copy of the kit behaved exactly as frozen. A run that differs is a finding, and findings are first-class submissions in CCB. The founding reference run and the frozen record it matches stand in results/LEDGER.md.

Know the scope before citing anything. The kit examines a fixture reference engine, a small self-contained model of the record-layer semantics, so a pass establishes that the claimed semantics are coherent, frozen, and reproducible at local record-layer strength. It establishes nothing about any deployed system, including any ARC system. Every CCB Quick result carries the grade SYNTHETIC TEST, and the grade travels with the result wherever it is quoted.

## Step 4, file the result in four parts

A result is filed in four parts, and all four are required:

1. The claim, in one sentence, stating what the run establishes and at what scope.
2. The commands, exactly as run, with the kit archive digest, the entry command, and your environment in your own words.
3. The evidence, meaning your unedited results.json as a whole file, including the results digest your run printed.
4. The receipt, meaning the place the result stands published under your own name or handle, so another examiner can find it and reproduce it.

File on the challenge door at https://github.com/arc-open-governance/agent-consequence-challenge/issues/6. A result counts when another independently controlled examiner can reproduce it from what you submitted, and raw output by itself does not count. The full participation rules, including how to contribute a case of your own, stand in PARTICIPATION.md in this repository.

One open slot is worth naming directly. The kit has been independently reproduced once, cold, by lokibran on 2026-11-20 at the identical digest, and that run stands as conformance rather than a counted reproduction. A second independently controlled reproduction is what turns that conformance into a counted reproduction under the kit's submitting rules, and that examination is open to whoever takes it up. The full accounting of the kit's independent status stands in docs/RECONCILIATION.md.
