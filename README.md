# Maker Lab

Reproducible experiments in AI agents doing physical design and fabrication
work. The lab turns bounded design-to-build workloads into correctness
evidence, measurements and adoption decisions for named consumers.

Maker Lab studies CAD-connected agents, parametric design, sourcing and bills
of materials, design-for-manufacturing checks, and whether analysis assumptions
such as material, infill and tolerances actually reach build instructions and
print or cut settings.

## Current state

This repository is a planning skeleton. There is no executable experiment and
no retained run evidence yet. Work stays measure-first and default-off. Vendor
write-ups, X posts and marketing figures are related work, not lab results, and
are never imported as targets.

The first lane logs Normal's Project Heavy Lift write-up as related work and
defines an assumption-transfer check: every assumption used in analysis must
survive into the fabrication instructions. No harness or shop procedure is
added until that check is specified and reviewed.

A candidate local consumer is a desktop FDM 3D printer operated locally. The
lab stays generic. That printer is not a required fixture, and the lab does not
invent additional shop hardware.

## Ownership

| Repository | Owns |
| --- | --- |
| **Maker Lab** | Design-to-build fixtures, research adapters, assumption-transfer and design-for-manufacturing checks, sourcing and documentation comparisons, measurement protocols and retained evidence |
| Named consumers | Product design, shop practice, machine setup and whether to adopt a lab finding |

The lab does not own a CAD kernel, a slicer, printer firmware, a sourcing
marketplace or any flight, safety or regulatory certification. A lab report is
evidence for a consumer decision, not authority to change a product or to
release a part.

## Start here

- [Experiment and evidence protocol](docs/experiment-protocol.md)
- [Roadmap](docs/roadmap.md)
- [OpenSpec change structure](openspec/README.md)

Generated runs belong in ignored `runs/`; compact reviewed records belong in
`evidence/`. New experiments use the OpenSpec change structure. No experiment
adapter or harness is added until its change is reviewed.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
option.
