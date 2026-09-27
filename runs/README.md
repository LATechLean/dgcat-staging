# Run log

One directory per overnight run, named by date: `runs/YYYY-MM-DD/`, with a
suffix when there is more than one in a day.

Each run directory contains:

- `NOTES.md`      — what was attempted, which blueprint nodes, the prompt shape,
                    the model, wall-clock start and stop, and the outcome in one
                    honest sentence.
- `skeleton/`     — the PI-written input: statements with `sorry`, definitions
                    already fixed.
- `output/`       — exactly what the agent produced, unedited. Including the
                    failures. Especially the failures.

Nothing in here is edited after the fact. Corrections belong in the development
checkout, not in the record of what the machine actually did.
