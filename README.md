# Dashboard image upload evidence for NousResearch/hermes-agent#106448

These are unmodified browser captures of harmless isolated test content, not the user's private screenshot.

Baseline: 72a3277cd7937fd0f0a2a3e3fddbed21d7b1c8bd, existing dashboard and TUI. Upload succeeds, then /image text corrupts a nonempty draft and an unsolicited Return is sent. In this run the Return is consumed by completion; no model turn is claimed.

Working: local standalone upload/picker + deliberate Add to draft milestone. Real xterm, PTY, Ink TUI, HTTP upload/storage and image.attach. The final ChatPage-MsDzixgr.js bundle SHA-256 is 7bdf77b74f692d811ef314dc18c315b055513f362432b1a92242e31e9b3e98c0. Existing TUI bundle reused; not claimed freshly rebuilt.

Mobile screenshot: Linux Playwright Chromium 145.0.7632.6, 390x844 CSS viewport/touch emulation. NOT a physical iPhone or Mac test. Linux WebKit 26.0 was also verified locally. File input bytes and ClipboardEvent/DataTransfer are programmatically supplied, not real OS clipboard/Photos validation.

Each positive capture shows a real TUI image token and preserved draft. A subsequent deliberate Enter was verified on the same TUI session using an explicitly labeled prompt.submit test fixture that stops before the model. NO actual model/vision turn was called or fabricated.

This remains work in progress: Add to draft is explicit (not automatic), no dashboard attachment acknowledgement, concurrent typing/overlays and physical Mac/iPhone tests remain acceptance gates. Nothing deployed.
