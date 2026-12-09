---
id: example.verify-first-boot
type: procedure
title: Verify First Boot
summary: Verify first boot on the active FirstBoot target using semihosted Hello World output.
status: draft
license: Apache-2.0
---

# Verify first boot

1. Confirm that `FirstBoot.csolution.yml` is active and that
   `FirstBoot.Debug+CM4` is selected. Check the Arm FVP debugger configuration
   before building or launching.
2. Build through CDA's `cmsis_action`. If the build fails, report its
   diagnostics.
3. Run the image and check **CMSIS Run** for the exact line `Hello World`.
   Semihosting is always enabled for this example. A successful exit confirms
   that the run completed.
4. Report the active target, build result, and the observed `Hello World`
   output. If the output console is inaccessible, ask for the visible line and
   report output verification as pending.
