# Coding standards

Read during review. `tests/check.sh` enforces the mechanical rules; these are the judgement calls.

## Confirm the mouse before writing to it

The ATTACK SHARK X3 and DELUX M900 receivers share the USB id `1d57:fa60` and vendor interface 2; only the model byte of report 3 (`report[1]`: X3 `0x10`, M900 `0x3d`) tells them apart (`docs/re/findings.md`, "VID/PID and identification"). Code that writes a feature report over the receiver first sees, read-only, a report carrying this plugin's model (`0x10`) on that node, and code that reads reports drops other models. A change that adds a write path or a receiver id carries a test with another mouse's reports on a second node.

## Decisions mirrored from the sibling

`com.aeonarc.delux-m900` shares the receiver logic and the panel with this plugin. When a change mirrors one already merged there, the "Review judgments" of the sibling's PR are settled: follow them, and reopen one only for a reason specific to this plugin. A finding that applies to both plugins also goes to the sibling as an issue.
