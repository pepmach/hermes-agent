# Dashboard file attachments: verification receipt

## Source and final results

Prepared against upstream main `a6102b8d809d6b32824757b547b60f9d22d6a88e`, as a standalone change with no unmerged-PR dependency. The feature has 51 changed/deleted entries. All feature entries matched the user-accepted toolbar build before the latest-main transplant; the only integration delta is the five upstream-overlap files and removal of one trailing blank line in a test.

- Web: **338 tests passed / 42 files**.
- Native TUI: **1810 tests passed / 171 files**.
- Affected Python selection: **2277 tests passed / 148 files**, zero failures, per-file retries disabled.
- Web app/tooling and TUI typechecks, fresh builds, scoped ESLint and Git whitespace checks: exit 0. ESLint reports 3 web and 7 TUI warnings; this is not a warning-free claim.
- **14 browser cases**, all passed: Chromium picker, synthetic file-payload paste/drop, WebKit picker, edits during upload, retry, duplicate requests, stale submit/new-chat/refresh/profile-switch, ordinary text paste, legacy native image submission, named-profile picker.
- Gate verified **12438 frozen source files**, **51 changed/deleted entries**, **48 served assets**, actual stored fixture hashes, native acknowledgements and deliberate submit parameters.
- Fresh native bundle SHA-256: `20955d2ad3143d26daeac03fd406a4c6042e07ec4f28af0e61f479f3fc2d4981`.
- Independent AI-assisted feature/security/toolbar reviews were followed by a separate latest-main integration review. No remaining findings in those review scopes; this is not a human maintainer approval or formal security audit.

## Preserved failures and bounds

The first broad Python run had 2,276 passes and one timeout in the existing `test_ws_orphan_reap_releases_resume_lock_before_slow_teardown` (one-second wait for a teardown event). The focused test then passed on both untouched upstream and PR source. The entire upstream test file passed (639 tests), and a full rerun of the unchanged PR selection passed (2,277 tests, zero failures). No timeout was relaxed and no production or test source changed to obtain the rerun. The original failure remains in local evidence. The exact timing cause was not conclusively isolated; this is an observed intermittent failure, not a claimed fixed bug or reproduced baseline failure.

The first TUI run lacked the local Ink package's built entrypoint. After `npm run build:ink`, the full TUI suite passed. The original setup failure is retained separately and is not counted as a product regression.

Automated browser runs use harmless fixture bytes, actual HTTP/PTY/native draft behavior, and an explicit no-model submit boundary. Phone layout is viewport emulation. A separate manual Mac-browser test over an SSH tunnel used a real model: the user supplied the CSV-analysis screenshot and confirmed passing. No physical iPhone test or real vision response is claimed. Returned financial analysis is not an independent audit of the CSV.

## Reproduction commands

From a normal dependency-installed checkout:

```sh
(cd web && node ../node_modules/vitest/vitest.mjs run)
(cd web && node ../node_modules/typescript/bin/tsc -p tsconfig.app.json --noEmit)
(cd web && node ../node_modules/typescript/bin/tsc -p tsconfig.node.json --noEmit)
(cd web && node ../node_modules/vite/bin/vite.js build)
(cd ui-tui && npm run build:ink)
(cd ui-tui && node scripts/build.mjs)
(cd ui-tui && node ../node_modules/vitest/vitest.mjs run)
(cd ui-tui && node ../node_modules/typescript/bin/tsc --noEmit -p tsconfig.json)
```

Actual canonical Python selection (repository-relative paths):

```sh
scripts/run_tests.sh \
  -j \
  4 \
  tests/agent/test_context_references.py \
  tests/agent/test_image_routing.py \
  tests/agent/test_plugin_context_references.py \
  tests/hermes_cli/test_dashboard_auth_ws_auth.py \
  tests/hermes_cli/test_dashboard_auth_ws_tickets.py \
  tests/hermes_cli/test_dashboard_file_upload.py \
  tests/hermes_cli/test_dashboard_image_upload.py \
  tests/hermes_cli/test_pty_bridge.py \
  tests/hermes_cli/test_pty_draft_control.py \
  tests/hermes_cli/test_web_pty_draft_routes.py \
  tests/hermes_cli/test_web_server.py \
  tests/hermes_cli/test_web_server_host_header.py \
  tests/hermes_cli/test_web_server_pty_idle_backoff.py \
  tests/hermes_cli/test_web_server_pty_import.py \
  tests/hermes_cli/test_web_server_pty_reconnect.py \
  tests/test_pty_keepalive_ws.py \
  tests/test_pty_session.py \
  tests/test_tui_gateway_queue_on_busy.py \
  tests/test_tui_gateway_server.py \
  tests/tools/test_vision_native_fast_path.py \
  tests/tools/test_vision_region.py \
  tests/tools/test_vision_tools.py \
  tests/tui_gateway \
  --file-retries \
  0 \
  -q \
  --tb=short
```

The isolated acceptance and verification runtimes are not installed over the user's normal dashboard. Screenshot assets are on this fork-only evidence branch; raw CSV data, credentials, private notes, model logs and runtime state are excluded.
