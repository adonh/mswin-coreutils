# Proposal

## Why

The Inno Setup installer (`coreutils.iss`) currently sets `PrivilegesRequired=admin` with no override allowed, so installing Coreutils for Windows always requires administrator privileges and `winget install Microsoft.Coreutils --scope user` is unsupported. Enabling per-user installation lets non-admin users install, configure, and manage Coreutils via WinGet or the standalone installer without UAC elevation.

## What Changes

- Enable dual-scope (machine and per-user) installation in `coreutils.iss` using `PrivilegesRequiredOverridesAllowed=dialog`, supporting both WinGet CLI flags (`/CURRENTUSER` / `/ALLUSERS`) and the interactive install-mode dialog while preserving machine-scope as the default.
- Make installer registry entries (`DefaultFind`, `DefaultSort`, base key, and a new `InstallDir` value) scope-aware using Inno Setup's `HKA` root (`HKLM` for machine installs, `HKCU` for user installs).
- Make installer `PATH` modification scope-aware: update `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` (inserting before `System32`) in machine mode, and `HKCU\Environment` (handling missing or empty `Path`) in user mode. Update the `addtopath` task description to be scope-neutral.
- Update PowerShell profile integration (`coreutils.iss` and `src/pwsh-install.ps1`) to use the install scope's registry hive (`HKLM` vs `HKCU`), disable the all-users PowerShell option in user mode, skip system-wide MSI PowerShell profiles when running in user mode, and avoid rewriting untouched profiles on uninstall.
- Update `coreutils-manager` (`src/manager.rs`) to detect whether the current installation is user-scoped or machine-scoped via `InstallDir`, use the corresponding registry hive (`HKCU` vs `HKLM`) for `DisabledUtilities`, skip UAC self-elevation for user-scoped installs, and pass `-InstallScope` to `pwsh-install.ps1`.
- Update `src/nthelpers.rs` (`DefaultFind` and `DefaultSort` lookups) to read from `HKCU` with fallback to `HKLM` so user-scope preferences take effect without breaking machine-scope installs.
- Document user-scope installation (`winget install Microsoft.Coreutils --scope user`) and the Windows `PATH` precedence caveat (System `PATH`, including `System32`, precedes User `PATH`) in `README.md`.

## Capabilities

### New Capabilities
- `windows-installer`: Dual-scope (machine and per-user) Inno Setup installation and uninstallation behavior, including WinGet `--scope user` / `--scope machine` support, interactive scope selection, scope-aware registry and `PATH` management, and PowerShell profile integration.
- `scope-aware-runtime`: Scope-aware runtime configuration and management for `coreutils-manager`, `pwsh-install.ps1`, and `find`/`sort` default flavor resolution across `HKCU` and `HKLM`.

### Modified Capabilities
<!-- None — no existing specs in openspec/specs/. -->

## Impact

- **Installer**: `coreutils.iss`
- **PowerShell integration**: `src/pwsh-install.ps1`
- **Rust runtime**: `src/manager.rs`, `src/nthelpers.rs`
- **Documentation**: `README.md`
- **External / Out of Scope**: Updating the WinGet package manifest in `microsoft/winget-pkgs` (adding `Scope: user` / `Scope: machine` installer entries) is tracked separately in that repository once a release with these installer changes is published.
