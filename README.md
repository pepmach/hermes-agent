# Dashboard file-attachment evidence for #106448

These images are evidence only; this orphan branch is not a dependency of the implementation PR.

- `desktop-idle.png`: actual isolated Chromium dashboard with matching Upload/Copy controls; model-blocked browser fixture, not a real model turn.
- `mobile-toolbar.png`: crop of the actual 390-CSS-pixel Chromium viewport screenshot showing the same matching controls. Mobile emulation, not a physical iPhone test. Only the crop was applied.
- `manual-csv-analysis.png`: original user-supplied screenshot, explicitly authorized for PR inclusion. Manual test from the Mac browser through an SSH tunnel to the isolated WSL dashboard with a real model. The uploaded CSV appears as an `@file:` reference; the agent uses code/terminal tools and returns maximum/minimum volume dates. This demonstrates file consumption and a returned analysis, not independent validation of the financial data.

The automated screenshots and manual test precede the latest-main transplant; they document the user-accepted attachment implementation and final toolbar styling. The PR describes fresh compatibility verification separately.

No CSV data file, credentials, private notes, or runtime state is included. Screenshots are not mockups.
