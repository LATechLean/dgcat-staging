# dgcat-staging

Public record of machine-generated drafts. Read `README.md` first; it states the
purpose and the rule. See `../CLAUDE.md` for the project.

## What a run is

Input: a skeleton the PI wrote (Lean file with statements and `sorry`, inside
definitions fixed in the blueprint). Task: attempt the proofs marked routine,
against a live Lean server, until they compile or the budget is exhausted.
Output: everything produced, unfiltered.

## Run protocol

1. Each run lives in `runs/YYYY-MM-DD-<short-name>/` containing:
   - `skeleton.lean` — the input, byte for byte, never modified;
   - the Lean files produced, with the attempt state at the end of the run;
   - `NOTES.md` — model and Claude Code version, start and end time, what was
     attempted, which declarations compiled, which did not and where they stuck,
     and any point where the run wanted to change a definition (it may not).
2. **Never modify a definition or a statement.** If a statement looks wrong,
   record that in `NOTES.md` and move on.
3. **Never touch `../dev/` or any mathlib checkout from a run.** Nothing moves
   from here to mathlib except by the PI re-deriving it by hand.
4. Stop at the run's stated budget. Do not start a second run without being asked.
5. Report honestly: "0 of 7 closed" is a complete and useful result.

## Build

This repo depends on mathlib at `farmanb/mathlib4` branch `dgcat`, matching
`../dev/`. On the Linux desktop:

```
lake update mathlib && lake exe cache get && lake build
```

Runs execute on the office Linux desktop, not on the laptop. Session metrics on
that machine come from its own Claude Code hook and `ccusage`.
