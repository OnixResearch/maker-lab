# Experiment protocol

## Evidence classes

Keep source inspection, related-work notes, authored fixtures, assumption
transfer checks, issued fabrication instructions, and physical
fabrication or inspection results distinct. A vendor write-up or X post can
motivate a lane. It is not a lab measurement and it does not supply a target.

There is no passing experimental result until a reviewed adapter or harness
executes against a frozen fixture. The planning skeleton in this repository
establishes questions and publication rules only.

## Exact inputs before comparisons

A comparable run identifies the lab source revision, dirty-tree disposition,
fixture and CAD identities, analysis inputs and the assumptions used, issued
build instructions, and the fabrication settings that would actually be used,
including material, infill or stock, tolerances, tool or machine identity, and
slicer or CAM revision where those apply. A product version string or moving
branch name alone is insufficient.

Unknown fields stay unknown. A development run with incomplete provenance may
help debugging but cannot become a qualified comparison by adding a label
later. Fields that do not apply to a paperwork-only check are explicitly
inapplicable, not invented machine identities. Identifiers and measurements
are different facts.

## Assumption transfer

The first correctness gate is assumption transfer. Every assumption used to
accept an analysis result must appear, with the same meaning, in the
fabrication instructions and in the settings that would be sent to a printer,
cutter or other process. A setting that is implied, defaulted, or left to the
operator is a miss, not a pass.

A disagreement between analysis and instructions, such as a part analyzed as
solid and issued at a sparse infill, is a failed transfer even if no part is
printed. Physical fabrication, when it is later in scope, is a separate
evidence class. It may confirm or contradict the issued settings; it does not
replace the paperwork check.

## Correctness before speed or cost

Freeze the fixture, the assumption list, the instruction format and the
pass-or-fail rule before looking at results. Required transfer and consistency
gates pass before any timing, cost, or throughput claim.

No duration, page count, variant count, mass, payload, or other figure from a
vendor write-up or X post is used as a threshold or as a lab result. Report
complete populations, including unsupported, incomplete and failed transfers.
A missing instruction cannot disappear from the denominator.

## Physical measurements

Physical prints, cuts or flights are out of scope until a reviewed change says
otherwise. When they are added, predeclare the machine, material, settings,
trial count, inspection method and decision thresholds. Retain the issued
settings and the settings that were actually used. A successful physical part
does not excuse a failed transfer check. An untested machine or setting is
unsupported, not implied success.

## Publication

Write each run to a new caller-selected directory under ignored `runs/`; never
overwrite an earlier trial. Retain inputs and provenance, transfer outcomes,
raw samples when measured, and a human-readable summary. Publish `COMPLETE`
last. Always read the report's outcome separately from the marker. Publication
completeness is not experiment success.

Commit only compact reviewed evidence with exact provenance and limitations.
Private CAD, credentials, vendor accounts and raw machine logs stay outside
source. Report which commands and cohorts actually ran.
