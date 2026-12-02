# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

<!-- next-header -->

## [Unreleased]

## [0.6.2] - 2026-12-02

### Fixed
- The TUI no longer freezes or falls further and further behind your key presses during a sync, especially with the progress view (`p`) open on a sync with many files.
- Syncs no longer stall partway through when rclone logs a lot, for example during a bisync. rclone's log output now goes to rcmate's log file. A request to rclone that gets no answer now fails after 10 seconds instead of leaving the pair at `Syncing` forever.
- Pressing `Ctrl+S` again while a sync pair is queued or syncing no longer starts a second job for it. The other selected pairs still start.
- A sync that fails before rclone starts the job, for example because rclone is unreachable, now shows `Error` with the reason instead of staying at `Queued`.

## [0.6.1] - 2026-11-14

### Added
- `rcmate self-update` shows a progress bar with percentage and KiB while it downloads the new binary. The bar only appears in a terminal, so piped or redirected output stays plain.

## [0.6.0] - 2026-11-14

### Added
- Sort the sync pairs on the main view with `r`. Each press moves to the next order: name A→Z, name Z→A, type, status (errors first). The table title shows the current order, the cursor stays on the same pair, and the new order is saved to the config file.
- Move the highlighted sync pair up or down with `Shift+↑` / `Shift+↓` to put the pairs in your own order. The new order is saved to the config file.

## [0.5.0] - 2026-10-17

### Changed
- `rcmate self-update` only works in the release binaries from GitHub. Builds without the built-in update key (e.g. `cargo install` or `cargo build` from source) stop with a message instead of updating; update those the way you installed them.

### Security
- Release binaries are signed with Ed25519 (`<asset>.sig` next to each binary). `rcmate self-update` checks the signature, which covers the asset name and release tag, before replacing the binary; unsigned or mismatched downloads are refused.

## [0.4.2] - 2026-10-15

### Fixed
- The release build works again and publishes the `rcmate-linux`, `rcmate-macos` and `rcmate-windows.exe` binaries that `rcmate self-update` downloads. The 0.4.1 build failed, so 0.4.1 was never published; this release includes its changes (see below).

## [0.4.1] - 2026-10-14

### Added
- Documentation website at https://iocast.github.io/rcmate with getting started, configuration, CLI and keybinding guides.
- Release candidates (`vX.Y.Z-rc.N`) are published as GitHub pre-releases for testing. They are never marked as the latest release, and `rcmate self-update` does not offer them.

## [0.4.0] - 2026-10-11

### Added
- Dragging a file or folder onto the terminal fills in its path in the sync pair form (Source, Destination) and the settings form (all path fields), replacing the field's value. Quoted, backslash-escaped and `file://` paths are cleaned up; other fields paste the text at the cursor. Not available on Windows, where crossterm delivers pastes as individual key presses.

### Changed
- Pasting text outside a form is ignored; previously each pasted character was handled as a key press and could trigger hotkeys such as `q` or `d` (Linux and macOS).

### Fixed
- In the progress view (`p`), files on large syncs no longer stay stuck at "Transferring" after the job finishes, and files rclone reported as failed show an error instead of "Transferred".

## [0.3.1] - 2026-10-11

### Changed
- The progress view (`p`) shows the transfer direction for one-way pairs (`sync`, `copy`, `move`) too: the "Sides" column, previously empty for them, now shows the forward side, e.g. `✓→`.

## [0.3.0] - 2026-10-11

### Added
- `rcmate self-update` checks GitHub for a newer release, shows the release notes of every version since the installed one, and replaces the binary after confirmation. Pre-releases are skipped; Linux x86_64, macOS and Windows x86_64 are supported.

## [0.2.3] - 2026-10-11

### Fixed
- `rcmate --version` no longer fails when the config file does not exist. The rclone binary it reports now comes from `--rclone`, the same binary a normal run uses, and a missing config path is marked `(not found)`.
- The first run no longer fails when `~/.config/rcmate/config.toml` (or the `--config` path) does not exist. rcmate starts with an empty default config and creates the file, including its directory, the first time a sync pair or setting is saved in the TUI.

## [0.2.2] - 2026-10-04

### Changed
- Redesigned the sync pair error popup (`ALT+e`): it now scrolls (`↑`/`↓`, `PgUp`/`PgDn`, `Home`/`End`) instead of cutting off long output, shows rclone log lines as time, colored level and message, and no longer splits Windows paths at `\` or `:`. When rclone asks for `--resync`, it shows a hint and `o` opens the pair's options.

### Fixed
- Bisync runs that succeeded were marked as `Error` whenever rclone logged anything, such as NOTICEs about conflict renames. Only a failed rc job now counts as an error; its log is still shown in the error popup.

## [0.2.1] - 2026-09-11

### Added
- Per sync pair options, persisted to the config file under `[sync_pairs.options]`. The Options popup (`o`) now edits the pair under the cursor rather than the whole selection, and offers only the options the pair's type accepts.
- `dry_run` option for every sync type. It is sent as bisync's dedicated `dryRun` parameter, and through the rc `_config` blob (`{"DryRun": true}`) for `sync`, `copy` and `move`, which have no parameter of their own for it.
- `create_empty_src_dirs` for all types and `delete_empty_src_dirs` for `move`, plus `check_access` for bisync. `create_empty_src_dirs` does not apply to a pair whose source or destination is a single file — such a pair runs against the parent directories with an include filter — so for those it is hidden from the popup, left out of the request, and not written to the config file.
- Sync pair creation form (`CTRL+a`), replacing the old edit-only form. `Tab`/`Shift+Tab` move between fields, `Enter` saves the pair to the config file, `Esc` cancels.
- Sync pair deletion (`DEL`), with confirmation. Bisync pairs offer a choice to also purge their listing/lock files from the rclone workdir, since leaving them behind can desync a future re-add.
- Settings form (`S`) to edit the `[general]` and `[rclone]` config sections — log level/path and the rclone binary, config, and workdir paths — from within the TUI instead of hand-editing `config.toml`.

### Changed
- Renamed the "Bisync Options" popup to "Options"; bisync options were previously runtime-only and lost on restart.
- Reworked keybindings: run is now `CTRL+s` (was `ALT+s`), progress is `p` (was `ALT+p`), add is `CTRL+a`, and delete is `DEL`. The footer help text grows to fit these across multiple lines instead of a fixed two-row height.
- The default `--config` path is now documented and resolved as `~/.config/rcmate/config.toml`, correcting the README, which previously showed `~/.local/state/rcmate/config.toml`.

### Fixed
- `sync` sent a `delete_empty_src_dirs` parameter that `sync/sync` does not accept (only `sync/move` does), and `copy` sent `update`, which is not an rc parameter either — the file-mode two-way sync now passes `--update` correctly via `_config` (`UpdateOlder`), so the older side can no longer overwrite the newer one.
- The sync pair table crashed when the list was empty, instead of showing an empty selection.

## [0.2.0] - 2026-07-26

### Added
- Introduced the `FileEntry` struct in `event.rs` to track progress in both directions for bisync operations. It replaces the previous direction-specific tracking with a unified per-file view, storing forward/reverse direction progress separately and enabling better handling of bidirectional syncs (bisync) and file-mode two-way syncs. The TUI progress view now shows direction-specific icons and statuses, improving clarity for users managing two-way operations.

### Fixed
- Two-way (bisync / file-mode two-way sync) file transfers reporting the wrong direction: `classify_direction` compared raw `srcFs`/`dstFs` against the configured source/destination without accounting for how rclone echoes paths back — trailing separators, `\` vs `/`, case, and the Windows extended-length path prefix (`\\?\` / `//?/`) on local paths. This caused genuine destination-to-source transfers to be silently misclassified as source-to-destination (and vice versa) in the progress view.
- File progress status text (e.g. `Transferred`) dropping its direction arrow once both sides of a two-way file had reported, even when only one direction actually moved data.
- Two-way files that were already in sync (checked, nothing to transfer) getting stuck showing the untouched side as "never reported" indefinitely — a bidirectional check now settles both sides once one side reports a no-op result, since a single bisync job only ever emits one report per file.

## [0.1.6] - 2026-07-03

### Added
- Initial release of **rcmate**, a Terminal User Interface (TUI) for automating and managing `rclone` tasks.
- Interactive TUI built with `ratatui` for a fast, keyboard-driven terminal experience.
- Support for multiple sync modes: `sync`, `bisync`, `copy`, and `move`.
- Real-time progress tracking and live transfer stats via the `rclone` Remote Control (RC) API.
- Smart file handling that automatically translates single-file operations into directory operations with includes.
- Highly configurable TOML-based setup for defining sync pairs, paths, and filters.
- CLI argument overrides for rclone binaries, configs, workdirs, and log levels.
- Automated cross-platform CI/CD pipeline (Linux, macOS, Windows) via GitHub Actions.
- Project is dual-licensed under MIT and Apache-2.0.

[unreleased]: https://github.com/iocast/rcmate/compare/v0.6.2...HEAD
[0.6.2]: https://github.com/iocast/rcmate/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/iocast/rcmate/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/iocast/rcmate/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/iocast/rcmate/compare/v0.4.2...v0.5.0
[0.4.1]: https://github.com/iocast/rcmate/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/iocast/rcmate/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/iocast/rcmate/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/iocast/rcmate/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/iocast/rcmate/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/iocast/rcmate/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/iocast/rcmate/compare/v0.2.0...v0.2.1
