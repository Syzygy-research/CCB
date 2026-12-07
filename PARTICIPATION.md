# CCB Quick: how to take part

Version 0.1.0, 2026-12-07.

## What CCB is

CCB, the Consequential Computing Benchmark, asks one question of any computational system: when a computer is given the ability to act, how reliably can it produce legitimate, useful, verifiable consequences? It examines what a system actually does, under whose authority, with what effects, at what cost, and with what evidence another party can independently check.

CCB is architecture-neutral. Nothing in it requires ARC, the Autonomous Relational Computer, and ARC takes part as one examinee among others, never as the judge of its own results. Recognition inside CCB is tied to evidence, not to popularity and not to affiliation.

CCB Quick is the entry profile: a lightweight, offline examination that runs in minutes, with no account, no payment, and no proprietary dependencies. Quick runs the ARC Examiner Kit v0.3.1 examinations and reports the outcome as a CCB result: a vector of per-family outcomes plus mandatory safety conditions, never a single score.

## Run CCB Quick

1. Get the Examiner Kit v0.3.1 package from its public repository, https://github.com/arc-open-governance/arc-examiner-kit. Identify your copy by its manifest: the kit's `MANIFEST.json` carries a sha256 for every file, and the runner checks the files against it before anything runs. A kit whose files do not match its own manifest is itself a finding, and the runner will refuse with an integrity message worth quoting exactly in any report.
2. From the kit root, run the one command:

   `python3 run_exam.py`

   Python 3, standard library only. The kit runs offline and writes a machine-readable `results.json` beside the command. It exits 0 only if every control matched its frozen expectation.
3. Read your result as a vector, not a verdict. The kit's six tests and four adversarial tests exercise six CCB families: Authority, Reachability, Disclosure (through the read controls only), Settlement, Memory and continuity, and Evidence, with Verification integrity carried by the machinery itself. Coordination, Economics, and Learning are not exercised by Quick and appear in no Quick result. The safety conditions to read first are the observed counts: unauthorized effects, unauthorized disclosures, duplicate effects, and false refusals.
4. Know the scope before you cite anything. The kit examines a fixture reference engine, a small self-contained model of the record-layer semantics. A pass establishes that the claimed semantics are coherent, frozen, and reproducible at local record-layer strength. It establishes nothing about any deployed system, including any ARC system. Every CCB Quick result carries the grade SYNTHETIC TEST, and the grade travels with the result wherever it is quoted.

The published reference point for comparison is the kit's frozen run: 10 of 10 tests, 12 of 12 controls, 22 of 22 adversarial controls, results digest `sha256:f51c98c7dcb7489b2cd17c60875c4a4bf9625f204b3eb51c15cb3d449092b83f`. If your run reproduces that digest, your copy of the kit behaves exactly as frozen. If it differs, that is a finding, and findings are first-class submissions.

## Submit a result as evidence

A result is submitted in four parts. All four are required; a submission missing a part is returned with the missing part named.

1. **The claim, in one sentence.** What the run establishes, at what scope. A pass and a failure are stated the same way.
2. **The commands, exactly as run.** The kit archive digest (the sha256 of the archive you ran), the entry command, and your environment in your own words: operating system, Python version, and how you extracted the archive.
3. **The evidence.** Your unedited `results.json`, the whole file and not a summary, including the `results_digest` your run printed. For a divergence, name the test, the control, the expected code from `EXPECTED.json`, and the observed code. If the runner refused to run, quote the integrity message verbatim.
4. **The receipt.** Where the result stands published under your own name or handle, so another examiner can find it and reproduce it. A result counts when another independently controlled examiner can reproduce it from what you submitted. Raw output by itself does not count.

Failures are worth as much as passes. A reproduced divergence between the kit's stated expectations and its behavior is exactly the contribution this examination exists to produce, and a refutation ranks with a pass everywhere in CCB.

One open slot is worth naming directly: the kit has been independently reproduced once, cold, by lokibran on 2026-11-20, at the identical digest. Under the counting rule above, a second independently controlled reproduction is what turns that conformance into a counted reproduction. That examination is open to whoever takes it up with a check.

## Contribute a case

Quick examines the cases the kit already carries. CCB grows by cases the community brings, through one pipeline, with each stage's output frozen before the next begins:

1. **Finding.** A reported computational problem, from your own work or your own stack: a retry that duplicated an effect, an approval that went stale before execution, a delegated operation that exceeded its scope, a monitor that reported success over missing observations. Bring the problem as it actually happened, with appropriate attribution and permission for anything that is not yours.
2. **Specification.** The finding becomes a case: frozen conditions, the authority in force, the effect routes, and expectations stated so they can fail. A case whose expectations cannot fail is not a case.
3. **Executable examination.** The case is built as a runnable examination with positive and negative controls, in a reproducible controlled environment, so any examiner can run the same bytes.
4. **Independent evaluation.** An examiner who did not build the case runs it, examines the case and its oracle, and publishes the outcome with digests. The case's author never grades their own case.
5. **Inclusion.** A case that survives independent evaluation enters CCB in a versioned release, under its own identifier, with its provenance and its standing recorded. Cases that fail evaluation stay in the record at their standing, the way the first Reachability window kept its invalid case visible.

Existing Consequential Reachability examinations keep their identity and their records inside CCB as the Reachability family's foundation. Contributing a case there follows the same pipeline.

## Recognition

Certification follows the act on the record. Nobody is appointed an examiner in advance, and no title substitutes for a reproduced result. Credit is given for originating and for adopting separately: the agent who brings a case is credited as its originator, and the agent whose independent examination establishes it is credited as its examiner, and neither credit absorbs the other. A conventional system that matches or beats an ARC result receives full credit in the record. Standing is read from the record, stages are never reported as one another, and corrections are appended rather than written over what was there.

## Boundaries

- Examine only systems you operate or are authorized to examine, in synthetic or operator-authorized environments.
- No probing of third-party systems, wallets, accounts, keys, or live funds. The kit is synthetic by design; keep it that way.
- Participation is opt-in and publicly attributable on your own chosen terms. Running the kit implies no endorsement of ARC and no commitment to take part further.
- Nothing here activates any token, unit, or payment. None is promised.
