# FLETCH registry explorer acceptance

The [registry explorer](https://giodl73-repo.github.io/FLETCH/) applies
[CHARTER's workbench contract](https://github.com/giodl73-repo/CHARTER/blob/main/contracts/workbenches.md)
to inspecting declared source metadata. The [build guide](browser/inspector/README.md)
defines what validation and search establish.

| Requirement | Fixture and steps | Expected outcome | Observed outcome and evidence |
| --- | --- | --- | --- |
| One useful task | Open the bundled example at 390 CSS pixels. Search for `north`, run by keyboard, and download the report. | The search returns two declarations and the download matches the displayed native JSON. | Two matches. The downloaded JSON matched the displayed report exactly. |
| One failure and recovery | Set the first input record's `shafts` array to empty. Run inspection, then restore the original registry and rerun. | Editing disables the prior download. The invalid registry yields a missing-shaft finding and zero search rows. Recovery restores the original output. | The stale export disabled, the finding appeared, and the restored download matched the original byte for byte. |

Tested revision: `36cbe9e171709b56fcf10a6ca2620980cd5c9d6d`, as named in the
[live build receipt](https://giodl73-repo.github.io/FLETCH/provenance.json).
Reviewer and review date: Automated portfolio verification, 2026-12-15.
Environment: Windows, Chromium via Playwright, Rust 1.95.0.
Decision and open evidence: Mobile search and recovery passed. All four
native inspector tests passed. The registry report covers declarations and
their validation. Acquisition and cache custody have their own contracts.

    cargo +1.95.0 test --locked --manifest-path browser/inspector/Cargo.toml
