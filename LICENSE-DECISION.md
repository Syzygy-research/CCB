# The license decision, made 2026-12-07

Version 0.1.0, 2026-12-07.

## The decision

Decision made by Ricky, the founder of CCB, on 2026-12-07, and applied in this release:

- The code, tooling, result schema, and specification and procedural documents of CCB are licensed under the Apache License 2.0. The full text stands in the LICENSE file.
- The cases, case-derived data, and published results of CCB are licensed under the Creative Commons Attribution 4.0 International license, CC BY 4.0. The full text stands in the LICENSE-DATA file.

The NOTICE file states the division file by file, the attribution the CC BY 4.0 side requires, and the constraint from the RFC that the data license sits underneath each originator's stated terms rather than on top of them.

## The options analysis, kept as history

Before the decision, this document stated the realistic options neutrally, with what each would mean, so the decision could be made on its merits. That analysis stands below unchanged, as the record of what the decision was made from. The position it described before the decision, that this package carried no license and rights were reserved by default, no longer holds.

## Options for the code and the specification text

The benchmark's code, meaning the Quick wrapper and any future tooling, and its specification text, meaning the RFC and the result schema, are usually licensed together under one of the standard permissive licenses:

- The MIT License is the shortest and most permissive of the common options. It allows use, copying, modification, and redistribution with the copyright notice preserved, and it offers no express patent grant and no warranty. Its practical meaning for CCB is maximum ease of adoption with the fewest conditions a reuser will ever meet.
- The Apache License 2.0 is permissive in the same spirit and adds two things MIT does not carry. It grants an express patent license from contributors, and it states that it grants no right to use the licensor's trademarks, which matters for a benchmark whose name will be quoted by the systems it examines. Its practical meaning for CCB is adoption nearly as easy as MIT, with patent peace and a cleaner separation between using the material and using the CCB name.
- A copyleft license such as the GNU General Public License would require derivative works distributed to others to carry the same freedoms. Its practical meaning for CCB is a smaller pool of willing adopters among commercial harness builders, in exchange for a guarantee that improvements to the tooling stay open. Benchmarks that aim at universal adoption rarely choose this route, and the option is recorded here for completeness rather than as an expectation.

## The separate question of cases and results

Cases and published results are data rather than code, and code licenses fit them awkwardly, so the founding package treats them as a separate decision:

- The Creative Commons Attribution license, CC BY 4.0, allows reuse and adaptation of cases and results with attribution to their originators. Its practical meaning is that anyone may build on the case corpus while the credit lines that CCB treats as load-bearing travel with the material by legal obligation rather than by custom alone.
- The CC0 1.0 public domain dedication waives rights as far as the law allows and asks for nothing, not even attribution. Its practical meaning is the lowest possible friction for reuse, with originator credit resting on CCB's own record-keeping and norms rather than on a license condition.
- One constraint binds whichever data license is chosen, and it comes from the RFC rather than from licensing. A community finding enters the case pipeline with its originator credited, and any use beyond the public record the originator already made follows the originator's stated terms. A blanket data license over the corpus cannot override an individual contributor's stated terms, so the data decision has to be written to sit underneath the pipeline's consent rule rather than on top of it.

## What the decision changes and what it does not

The license choice governs copying, modification, and redistribution of this package and, if the data option is taken, of the case corpus and results. It does not change the examination rules, the grade vocabulary, or anyone's standing in the record, because those are earned by filed work under the RFC and are not property the license disposes of. The use of the CCB name itself is a trademark question rather than a copyright question, and none of the options above settles it.
