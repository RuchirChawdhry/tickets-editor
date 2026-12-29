# Manual Windows visual review

The workflow **Windows visual review (manual)** runs when explicitly dispatched
or when a specially named visual-review ref is pushed. Ordinary commits to
`main` and normal pull requests do not trigger it. Accepted ref patterns:

- Tag: `windows-visual-*` (for example, `windows-visual-20261122`).
- Branch: `windows-visual-*` (for example, `windows-visual-20261122-01`).

The branch option lets the connected GitHub integration trigger the workflow
without GitHub Actions dispatch permission: create a fresh matching branch
from the desired commit. Branch creation itself triggers a push event; no
additional commit is necessary. GitHub's tag API is not available through
the current integration, although you can push a matching tag yourself.

A repeated push to the same trigger branch cancels an earlier incomplete run
for that branch. Use a new ref name for a separate deliberate run.

## Run it

1. Open the repository's **Actions** tab.
2. Select **Windows visual review (manual)**.
3. Select **Run workflow**, choose the **main** branch, and configure the optional inputs:
   - `pull-request` (default: true)
   - `dir-name` (default: `screenshots/`)
   - `dir-location` (default: `./`, relative to repository root)
4. Open the completed run and download the **tickets-editor-windows-visual** artifact. On a successful capture of the current default-branch commit, changed PNGs are proposed in a screenshot-only PR. Logs stay in the artifact. If an automation branch contains unmerged changes, it captures artifacts without creating a PR against unrelated source.

The central action needs permission to create PRs: enable **Allow GitHub Actions to create and approve pull requests** in the repository's Actions settings or provide a scoped `SCREENSHOTS_PR_TOKEN` secret. It does not merge the PR.

The workflow builds the actual Electron app on a GitHub-hosted **windows-latest**
runner. Playwright opens it and tests the default title bar, project registration,
ticket editing, customization panel, pinning and ordering, 15 pinned commands,
the command palette, and saved preferences after restarting the application.

The test imports committed fixtures into **two separate temporary projects**:
`tests/fixtures/sample-tickets.jsonl` (16 tickets) and
`tests/fixtures/nested-tickets.json` (16 tickets in three milestone groups).
It checks both imports, then captures populated navigator, Ticket Fields and JSON
editor views. These are the real source-format import paths, not mocked tickets
rendered directly into the DOM.

Each successful state produces exactly one **`*-window.png`**, captured with ScreenOx Windows Graphics Capture (including the native caption controls). Playwright drives interactions and geometry assertions but does not export a redundant renderer screenshot. **`report.txt`** is artifact-only diagnostic evidence.

The shared [`ci-workflows/actions/screenshots`](https://github.com/RuchirChawdhry/ci-workflows/tree/main/actions/screenshots) composite installs ScreenOx 0.5.0 from NuGet using the runner's
preinstalled .NET 10 SDK and Windows Desktop Runtime. Capture uses
`screenox capture window 0x<HWND> --out <fresh-directory> --format png`.
It verifies the manifest's WGC mode and exact HWND, validates the PNG, and
copies it to the named artifact. WGC reads the window's composited surface,
including native caption controls, without sampling the visible desktop.
If the capture fails, the test fails instead of substituting desktop pixels.
Temporary ScreenOx capture directories are removed after each state.

If a test fails, the artifact also includes **failure-renderer.png** when
possible. Artifacts upload even if the test fails.

The test checks title-bar height (42px), caption reservation (140px),
settings-control borders and placement immediately left of native caption
buttons, icon-only branding, typography sizing, and ticket population. It captures screenshots for
manual visual inspection; **it does not perform pixel-baseline comparisons**.

The test uses a temporary project directory and isolated Electron user-data
profile. It does not change the user's real projects.

## Local Windows run

Use PowerShell in the repository root:

Install the .NET 10 SDK and Windows Desktop Runtime first, then:

    npm ci
    dotnet tool install --global ScreenOx --version 0.5.0
    npm run build
    npm run test:visual:windows

Local output files are saved in **artifacts/windows-visual/** unless `SCREENSHOT_DIR` is set. CI supplies a fresh absolute `SCREENSHOT_DIR` and copies validated PNGs into the configured repository path.

The existing Ubuntu Slim source-check workflow remains separate and
does not run Windows GUI tests. A successful Windows test proves behavior on
the hosted Windows environment, not every Windows display configuration.
