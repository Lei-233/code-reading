# Common Pitfalls

## Pitfall 1: Reading Everything
Symptom:
- huge token usage, weak conclusions

Fix:
- prioritize entry points and orchestrators first

## Pitfall 2: No Evidence Mapping
Symptom:
- analysis sounds right but cannot be verified

Fix:
- attach source path for each major finding

## Pitfall 3: Output Without Acceptance Criteria
Symptom:
- generated files exist but miss key sections

Fix:
- run file-level checklist from `rules/output-spec.md`

## Pitfall 4: Confusing Description With Flow
Symptom:
- module description exists but no call order

Fix:
- always include sequence-style main flow

## Pitfall 5: No Uncertainty Section
Symptom:
- overconfident conclusions

Fix:
- explicitly record unknowns and assumptions
