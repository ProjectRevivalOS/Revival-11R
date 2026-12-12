# Recovery

Full recovery execution and clean stock restoration are pending hardware qualification. A ROM restore and recovery of encrypted userdata or app-bound keys are separate outcomes.

## Collect evidence first

If Android fails to start, record the last successful operation, installation route, current slot, and exact sanitized error. Use supported bootloader entry and read-only diagnostics if available. Stop if fastboot or fastbootd cannot identify the device or if snapshot state is unavailable or active. Keep the installed slot and partition layout intact while investigating.

A second slot is a recovery option only if its full boot chain and logical contents are known to boot on this configuration. The existence of that slot alone does not establish recoverability. Never switch blindly or cancel a pending merge as a routine recovery step.

## Restore planning

Use a verified recovery inventory for the exact device and previous build. Preserve userdata and metadata while investigating. A clean stock recovery is a separate, destructive procedure that requires a complete trusted OnePlus 11R stock package, a usable backup, and review of the actual slot and snapshot state. Never relock while modified firmware is present. If data access is at risk, stop and use [support](SUPPORT.md).
