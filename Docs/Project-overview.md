# Python Projects architecture

Each program runs in its own foreground interpreter. The four entry points share no application code or data. Only the folder cleanup script modifies files. The calculator, converter and slot machine start reading input on import.

## Diagram navigation

The [editable architecture](Architecture.drawio) opens with a component map. Each program links to a detail page. Return links lead back to the map.

| Tab | Engineering question | Reference |
| --- | --- | --- |
| 00 Overview | Which entry points run on import, and which program writes to disk? | [Runtime and source history](../README.md) |
| 01 Slot Machine Flow | How do line count, stake, balance, sampling and payouts interact? When can the retry loop lose its exit? | [Slot machine](../slot-machine/slotmachine.py) |
| 02 Folder Cleanup Sequence | When are files selected, measured, confirmed and permanently removed? What can change between those operations? | [Cleanup](../folder-cleanup/cleanup.py) |
| 03 Calc & Converter Decisions | Which conversions happen before validation, and what happens on unknown operators or units? | [Calculator](../calc/README.md) and [converter](../weight-conversion/Converter.py) |
| 04 Dependencies & Failure Map | Which standard library calls can fail, what state survives and what can be recovered? | [Program reference](Programs.md) |

## Maintenance

[Getting started](Getting-started.md) covers requirements and launch commands. The [change guide](Change-guide.md) maps changes to functions, related behavior and manual checks. Line references describe the scripts at 19664b0d55c1. A change to a predicate, retry, error path or default also affects its diagram branch and the corresponding manual case.

## Runtime boundaries

None of the four programs opens a network connection, starts a worker, stores a database or requires a graphical interface. All interaction is through standard input and output. The scripts run directly without a package manifest, build or release pipeline. The cleanup sequence shows the filesystem boundary, including the interval between collecting a path and unlinking it.
