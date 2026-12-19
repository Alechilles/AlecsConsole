# Changelog

## Unreleased

- Updated the embedded Beacon telemetry runtime to 2.1.2, which no longer reports an error when it tries to add
  the `/beacon` command while this mod is still starting or already shut down.

## 1.2.0 - Update 8 Support - 2026-12-08

- Added Hytale Update 8 (`0.8`) support. One jar runs on Hytale `0.7` and `0.8`; Update 5 and Update 6 are no longer supported.
- Updated the embedded Beacon telemetry runtime to 2.1.0, so telemetry also starts on Hytale `0.8`.

## 1.1.4 - Telemetry Upload Hotfix - 2026-10-22

### Fixed

- Updated the embedded Beacon telemetry runtime to 2.0.5. When a telemetry upload hits a JVM error, such as
  running out of memory or native threads, it now counts as a failed upload and is retried later instead of
  crashing the upload thread and creating a flood of new crash reports.

## 1.1.3 - Update 7 Crash Hotfix - 2026-10-11

### Fixed

- Fixed a world crash when the console page refreshed on Hytale `0.7.0-pre.5` and later.

## 1.1.2 - Hytale Update 7 Compatibility - 2026-10-09

- Added Hytale Update 7 compatibility, including the `0.7.0-pre.4` pre-release, while retaining Update 5 and Update 6 support.

## 1.1.1 - Beacon Consent Hotfix - 2026-09-05

### Fixed

- Updated embedded Beacon to 2.0.1 to fix consent row toggles and keep the
  Enabled checkbox synchronized with the selected telemetry types.

## 1.1.0 - Beacon Reporting - 2026-09-05

- Embedded Beacon for Console crash reporting and standard usage stats. No separate Beacon installation is required.
- Added `/beacon consent` support with Console's icon. Operators can review or disable crash and stats reporting independently; both default to enabled.
- Added capture for Console setup/start failures and runtime crashes attributed to Console. Reporting failures do not prevent Console from loading or shutting down.
- Included Beacon's consent UI and runtime in both the release JAR and development asset pack.
- Kept Console searches, copied selections, and historical log files out of the reporting integration.
- Fixed the build clearing Console's CurseForge update-check project ID.

## 1.0.1 - Stable 0.6 Compatibility Hotfix - 2026-08-27

- Expanded declared Hytale Server compatibility to `>=0.5.0 <0.7.0`.

## 1.0.0

- Added a responsive in-game console for live server logs.
- Added on-demand browsing for current and previous server log files.
- Added same-host client log browsing with an optional local client log directory.
- Added severity, logger, and text filters with bounded results and pagination.
- Added pause and follow controls plus ordered multi-row selection for copying full log text.
- Added fixed limits for retained records, rendered rows, discovered files, historical results, and pending work.
- Added support for Hytale Server versions `>=0.5.0 <0.7.0`.
