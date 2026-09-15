# Beckhoff knowledge base provenance

> This page is **generated from the machine handoff and the TwinCAT solution**. Published from [`_docs/context/PROVENANCE.md`](https://github.com/Preliy/DT_PSA_OPCV_Beckhoff/blob/master/_docs/context/PROVENANCE.md) — **edit it there, not here.** Changes made in the wiki are overwritten on the next sync.


Read this before trusting anything else in `Beckhoff/_docs/context/`. It answers one question the twin's own provenance cannot: how current the **control** side is, and which build of the twin export it was matched against.

| | |
|---|---|
| Control platform | TwinCAT 3 · `PLC_1` AmsPort 851 · `SIM_1` AmsPort 852 |
| PLC snapshot | current, written `2026-08-27T18:11:49Z` |
| Type model | `TwinCAT_1/PLC/PLC_1/PLC_1.tmc` |
| Twin scene | `VC_Demo_1_Beckhoff_1` (reference for the root pages: `VC_Demo_1_Beckhoff_1`) |
| Twin export | `2026-08-23T17:09:36.0996372Z` (commit `5010e82 2026-08-23`) |
| Twin handoff | `_workflow/config/handoff/.machine.json` schema 2, commit `not committed` |
| Twin live-verified | no |
| Groups | 7 |
| Process-image symbols | 225 |
| Linked | 222 |

The twin half is stamped separately in [`_docs/context/PROVENANCE.md`](https://github.com/Preliy/DT_PSA_OPCV/wiki/Machine-Provenance). If the two disagree about how fresh the export is, this page is the one that is behind: re-run the root build first, then this one.
