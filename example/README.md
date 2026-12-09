# FirstBoot knowledge example

This example shows how CMSIS Developer Assistant (CDA) retrieves a
project-local knowledge entry and uses it to verify first boot. The supplied
target runs on the Cortex-M4 MPS2 FVP with Arm Compiler 6 and always uses
semihosting for its `Hello World` output.

## Run the example

1. Open the `example` directory in VS Code.
2. In the CMSIS view, use **Open Solution in Workspace** to open
   `FirstBoot.csolution.yml`. Activate the tools environment and refresh the
   solution to prepare its packs and startup files.
3. Run **CMSIS Developer Assistant: Build Workspace Knowledge Index**. CDA
   reads [`verify-first-boot.md`](.cmsis/kb/verify-first-boot.md) from
   `.cmsis/kb/` beside the solution and writes the workspace knowledge index.
4. Run **CMSIS Developer Assistant: Open Knowledge Browser** and find
   `example.verify-first-boot`.
5. Ask the configured agent: **Verify first boot for this project.**

For `FirstBoot.Debug+Simulator`, **CMSIS Run** prints the exact line `Hello World`
through FVP semihosting and keeps running. Stop the run after checking the
output.

To create your own entry, follow the [repository guide](../README.md).
