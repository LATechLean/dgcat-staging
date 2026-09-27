# dgcat-staging

**Machine-generated Lean drafts. Not reviewed, not correct, not mathlib-quality.
Do not read this repository as anyone's work product.**

This is the staging area for the project *Formalizing the dg-Enhancement of
Triangulated Categories*, supported by Anthropic's AI for Science program. Its
purpose is transparency: it records, unfiltered, what Claude Code produced in
bounded overnight runs, so that the distance between machine output and merged
library code can be checked by anyone rather than taken on trust.

## What is here

Dated run logs under `runs/`, one directory per run, each containing the Lean
files an agent produced, the skeleton it was given, and a short note recording
what was attempted. Most of it is verbose, non-idiomatic, or simply wrong. That
is expected, and it is the point: an honest record of what the drafts looked
like before a human touched them.

## What is not here

The project itself. The blueprint, the dependency graph, and the real Lean
development live at

  https://github.com/LATechLean/dgcat-blueprint

and the finished results are pull requests to mathlib.

## The rule

Nothing moves from this repository into mathlib by copying. Anything that
proceeds is re-derived by hand in the development checkout, understood line by
line, and disclosed in the pull request description with the tools used, per
mathlib's policy on AI-generated contributions:

  https://leanprover-community.github.io/contribute/index.html

Design decisions — how a dg-category is encoded, the enrichment route, the shape
of the API — are made by the author in the blueprint, not here. Runs work within
definitions that are already fixed.

## Why it is public

The project promised an auditable boundary between what Claude drafted and what
was merged, and a public record of it. A private staging area could not provide
that. Acceptance rates, review burden, and time per merged declaration are
reported alongside the pull requests; this repository is the underlying evidence
for those numbers.

## License

Apache 2.0, matching mathlib, since drafts are derived from the mathlib API.
