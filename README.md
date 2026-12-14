# Readme

This repository contains mathematical manuscripts and supporting proof artifacts produced by a named external human mathematician (Patricia Sorya), with the assistance of a publicly released Anthropic model (Claude Opus 5.5, used through Claude Code).

As part of postdoctoral development, the mathematician is evaluated on open research problems. These evaluations were expanded after exchanges with human mathematician colleagues. Some outputs build upon earlier results produced by the mathematician.

This collection includes results verified by a human mathematician, at different stages of peer review and formal verification. Not all have accompanying Lean formalizations. We will continue to update this repository with Lean formalizations as we obtain them.

Some of the unformalized results could have issues. We will endeavor to fix any such issues quickly. We are also exploring journal-hosted repositories for these materials.

In our view, these manuscripts are best understood as a form of polished academic papers, rather than raw research data. We do not defer to the math community on matters of credit, precedence, and concurrent work, as these are responsibilities a mathematician assumes when claiming a result.

## Navigating the collection

The current catalogue contains 1 manuscript organized into 1 family. A family groups related papers, which may include a principal result, companion arguments, consequences, or alternative proofs. Each family is classified by mathematical discipline.

* Start with the [overview](overview.pdf) for descriptions of the families.
* Use the [manuscript map](CONTENTS.md) to find individual papers and their supporting materials.
* The [`preprints/`](preprints/) directory contains PDFs, source files, and manuscript-specific citation and build instructions.
* The [Lean library](lean/README.md) and [formalization catalogue](lean/formalization.yaml) describe the available formal proofs, their associated papers, and verification configurations. The repository has ~0% top-line results formalized.
* Updates to the repo are described in the [history](history.md).

### Reasoning traces

We are also releasing unabridged transcripts of the mathematician's discussion with the model, covering the following results:

| Family | Subject |
| --- | --- |
| 001 | [Satellite knots with Seifert fibred 0-surgery](reasoning-traces/satellite-knots-seifert-fibred-0-surgery/index.html) |

A literature search was done in an earlier, separate chat with the model, which the first session refers to as the "other conversation."

## How the results were produced

The vast majority of results were obtained with the same procedure. The mathematician provided the strategy of the proof, the statements of the main lemmas, sketches of their proofs, and the results from the literature on which they rely. The model was used to turn these sketches into written proofs, to identify gaps and propose ways to fill them, to propose proofs of routine steps, to check computations and the logical structure of the arguments, to locate statements in the literature, and to help with the writing and the LaTeX formatting.

Over the course of the evaluation, the mathematician was posed approximately 1 problem. Aggregating the output into result families and manuscripts and requiring an appropriate level of significance led to the catalogue outlined above.

There are no exceptions to this fixed procedure. Additionally, every sentence of every writeup was reviewed by the mathematician, and most sentences were reworked by the mathematician for readability.

## Versions and citations

We will preserve the public release history of this collection. Corrections and revisions will be recorded as new versions, with previously released versions remaining accessible.

To cite the individual manuscript, use the BibTeX block in its directory.
