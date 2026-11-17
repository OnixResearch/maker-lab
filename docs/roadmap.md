# Research roadmap

## 1. Keep the lab a planning and evidence surface

Write the charter, protocol and first related-work note before any adapter,
harness or shop procedure. Do not treat a vendor write-up, an X post or a
marketing figure as a lab result. Do not import those figures as targets.

## 2. Define the assumption-transfer check

The first research lane is a default-off check: does every analysis assumption,
such as solid versus infill, material or tolerance, survive into the
fabrication instructions and the print or cut settings that would actually be
used? Specify the check, its fixture bounds and its publication rules in an
OpenSpec change, then review that change before writing a harness.

Normal's Project Heavy Lift write-up is related work for this lane, especially
the company's account of a landing-leg bracket that was analyzed as solid,
printed at 10 percent infill and broke. That account is a prompt for the check,
not a workload to reproduce and not a source of numeric targets.

## 3. Extend only for named consumers

| Area | First useful question |
| --- | --- |
| Assumption transfer | Which analysis assumptions are missing, weakened or contradicted in the build instructions? |
| Parametric design | Under a frozen brief, which declared parameters actually change the CAD or the cut list? |
| Sourcing and BOM | Does a proposed part list stay consistent with the frozen design and the stated constraints? |
| Design for manufacturing | Which issued settings would a printer or cutter actually use, and do they match the analysis? |

Each new lane needs a named consumer, a pinned baseline, independent
correctness conditions and finite resource limits. A candidate local consumer
is a Bambu Lab X1 Carbon in Denver; the lab does not treat that machine as
required, and it does not invent additional hardware.

No roadmap item creates a production dependency, a shop procedure or a
qualification automatically.
