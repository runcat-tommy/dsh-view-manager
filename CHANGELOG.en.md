# CHANGELOG

## [0.3.0] - 2026-12-23

### Release

- npm: `dsh-view-manager@0.3.0`
- GitHub: https://github.com/runcat-tommy/dsh-view-manager

### Changed

- **DeepSeek Harness 0.3 support**: added `engines.dsh: ^0.3.0-rc.4`, moved the four client host peers to the 0.3 line, and dropped the 0.1.x / 0.2.x claims.
- **Session tabs adaptation**: use the DSH 0.3 `[data-conversation-tabs]` container, match registrations by tab text instead of assuming every tab is visible, and cover the new More Views overflow menu. The public `conversation.view` registry remains the source of truth; DOM presentation adjustments stay limited to the missing filter/reorder extension points.

## [0.2.2] - 2026-10-16

### 🔧 Fixed

- **The package declared no host requirement at all, so the marketplace could only read it as `unknown`**: there were no `peerDependencies`, and the market's verdict only considers three kinds of declaration — `engines.dsh`, plus any `peerDependencies` entry that is both in the **host package inventory** and matches `@deepseek-ai/dsh*` (`deriveHostCompatibility` in `dshmarket/lib/discovery-compatibility.js`). With none of them, the plugin cannot say "I support 0.2.x".
  - Added 4 host peers — exactly the packages `dsh.client.inject` already lists: `@deepseek-ai/dsh-client-runtime` / `dsh-client-locale` / `dsh-client-ui-slots` / `dsh-client-ui-conversation`, all ranged **`^0.1.0-rc.6 || ^0.2.0-rc.1`**.
  - Why two segments instead of `^0.2.0-rc.1` alone: declaring only 0.2.x would mark users still on a 0.1.x host as `incompatible`. The two-segment range covers `0.1.0-rc.6` / `0.1.0-rc.8` / `0.1.1-rc.2` / `0.2.0-rc.2` / `0.2.1-alpha.4`. **If the two lines ever cannot coexist, 0.2.x wins and 0.1.x is dropped.**

### 📝 Notes

- No runtime change: `lib/` is byte-identical to 0.2.1.
- Evidence (host `0.2.0-rc.2`, using an out-of-tree `verify-compat.mjs` that calls dshmarket's own functions): `unknown` → `compatible`; the `profiles/web` health check reports no peer warning.
- Left as-is deliberately: `dsh.marketplace` still uses the old `{"source":"github","repo":...}` shape; the current documented shape is `{profiles, requiresBuildApproval, requiresRestart, manualSteps}`.

### 📦 Release

- Published to npmjs: `dsh-view-manager@0.2.2`

## [0.2.1] - 2026-09-14

### ✨ Added

- Added `screenshots.json`, declaring the marketplace preview images (one
  zh-UI and one en-UI screenshot) for plugin-marketplace detail pages

### 🔧 Fixed

- Corrected the `0.2.0` entry date in this file: the placeholder
  `2025-01-XX` is now `2026-09-01`, matching the git history

### 📦 Release

- Published to npmjs: `dsh-view-manager@0.2.1`

## [0.2.0] - 2026-09-01

### ✨ Added

- **Update reminders**: automatically checks the npm registry for newer
  versions; when one is found, a red badge appears on the **⚙ Runcat-Views**
  button and an update card shows at the top of the manager panel
  - **Update now**: shows the command to run, then executes
    `dsh plugin --profile web update dsh-view-manager` after confirmation
  - **Ignore this version**: stops reminding for that version (recorded in
    localStorage; can be restored via "Restore reminder")
  - **Later**: collapses the card without disturbing the user
  - After updating, the version is verified automatically; on success the
    user is prompted to restart the Web UI to apply
  - Local development mode (link/file source) disables the update button
    with an explanation
  - Failed checks stay silent; a manual "Check for updates" button is
    available in the panel
- Published to npm (`dsh plugin --profile web add dsh-view-manager`)

### 🔧 Fixed

- `package.json` `repository.url` corrected to
  https://github.com/runcat-tommy/dsh-view-manager

### 📦 Release

- Published to npmjs: `dsh-view-manager@0.2.0`
