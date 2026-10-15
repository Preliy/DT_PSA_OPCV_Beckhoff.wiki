# DrivePosition in TwinCAT

> This page is **generated from the machine handoff and the TwinCAT solution**. Published from [`_docs/context/devices/driveposition.md`](https://github.com/Preliy/DT_PSA_OPCV_Beckhoff/blob/master/_docs/context/devices/driveposition.md) — **edit it there, not here.** Changes made in the wiki are overwritten on the next sync.


**2 instances.** What this device type *is* - its authored description, its bit layout, the full instance list with twin paths - is in the main repo: [`DrivePosition`](https://github.com/Preliy/DT_PSA_OPCV/wiki/Device-DrivePosition). This page states only what TwinCAT makes of it.

## Control function blocks

| Control FB | Instances |
|---|---:|
| `FB_Component_BasicAxis` | 2 |

### `FB_Component_BasicAxis`

_No process-image members - this type reaches no terminal._

## Instances

| Symbol | Group | Control PLC path | Control FB |
|---|---|---|---|
| `Y_Lift` | FG_Transport | `MAIN.Machine.FG_Transport.Lift01.Y_Lift` | `FB_Component_BasicAxis` |
| `Y_Lift` | FG_Transport | `MAIN.Machine.FG_Transport.Lift02.Y_Lift` | `FB_Component_BasicAxis` |
