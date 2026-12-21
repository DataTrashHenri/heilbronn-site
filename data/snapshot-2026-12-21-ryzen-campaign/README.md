# Snapshot: Ryzen 7 9800X3D search campaign, 2026-12-21

Archive of 12 **new, previously unpublished** Heilbronn unit-square
configurations (n = 87, 88, 89, 90, 91, 92, 93, 95, 96, 98, 99, 100) produced by a
multi-strategy search campaign on an AMD Ryzen 7 9800X3D (`search.py` swarm:
dense / crop / tunnel / local / flip / global strategies with cross-size
configuration transfer).

## Verification

Every `coordinates.txt` was checked with the project's own exact-rational
verifier (`scripts/check_submission.py` → `build/vendor/verify_exact.py`):
all triples of each configuration are feasible in exact arithmetic and the
`exact.json` minimal polynomial has a root equal to the verified minimum
area (degree 1, since all coordinates are decimal rationals).

## Honest status vs. current records

Compared against the canonical entries of `tejstead/heilbronn-site@41ee965`
(current upstream main):

| n | value (min triangle area) | upstream canonical (41ee965) | delta | source file |
|---|---|---|---|---|
| 87 | 0.00073912293582 | 0.00077095318898 | -4.129% | campaign4/n087/best.txt |
| 88 | 0.00071833341107 | 0.00075233117841 | -4.519% | campaign4/n088/best.txt |
| 89 | 0.00071236515785 | 0.00073250633492 | -2.750% | campaign3/n089/best.txt |
| 90 | 0.00069708308819 | 0.00071886905293 | -3.031% | campaign2/n090/best.txt |
| 91 | 0.00068043360031 | 0.00070915808543 | -4.051% | campaign2/n091/best.txt |
| 92 | 0.00066211095437 | 0.00070457332552 | -6.027% | campaign2/n092/best.txt |
| 93 | 0.00064724215758 | 0.00068482299820 | -5.488% | campaign/n093/best.txt |
| 95 | 0.00061945291667 | 0.00066485211986 | -6.828% | campaign4/n095/best.txt |
| 96 | 0.00060414763678 | 0.00065953993534 | -8.399% | campaign5/n096/best.txt |
| 98 | 0.00058723577959 | 0.00062516842979 | -6.068% | campaign5/n098/best.txt |
| 99 | 0.00058021927292 | 0.00061653647849 | -5.891% | campaign5/n099/best.txt |
| 100 | 0.00057379776620 | 0.00060118883118 | -4.556% | campaign3/n100/best.txt |

**None of these configurations beats the current canonical records.** The
campaign's reported gains were measured against stale local reference
snapshots (the local `snapshot/2026-11-27` table), not the current upstream
records. This snapshot is kept for provenance and as a starting point for
future campaigns; it is deliberately *not* placed under
`data/sources/external/`, because the existing `square-n87..n100` submission
directories there already hold better configurations and PR policy forbids
replacing them with lower-valued ones.

Next step to target the actual records: rerun the campaign with
`search.py --refresh` (pulls the current published tables, so workers compare
against real records instead of the stale local snapshot).

Sizes n = 94 and n = 97 were searched but not improved (their best files were
verbatim copies of published configurations), so they are not included here.