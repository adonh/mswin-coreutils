# windows-installer Specification

## Purpose

Defines dual-scope (machine and per-user) Windows installation and uninstallation behavior for Coreutils for Windows, including WinGet `--scope user` and `--scope machine` support, scope-aware registry and `PATH` management, and PowerShell integration.

## Requirements

### Requirement: Dual-scope installation modes
The installer SHALL default to machine-scope installation and allow overriding to per-user installation through both command-line flags (`/CURRENTUSER`, `/ALLUSERS`) and the interactive install-mode dialog.

#### Scenario: Machine-scope default install
- **WHEN** the installer runs with `/ALLUSERS` or accepts the default machine-scope selection
- **THEN** it installs into the machine program files directory and requires administrator privileges

#### Scenario: Per-user install via CLI flag
- **WHEN** the installer runs with `/CURRENTUSER` (as invoked by `winget install Microsoft.Coreutils --scope user`)
- **THEN** it installs into the per-user programs directory without requiring administrator privileges

#### Scenario: Per-user install via interactive dialog
- **WHEN** a user runs the installer interactively and selects "Install for me only"
- **THEN** it proceeds in per-user mode without triggering UAC elevation

### Requirement: Scope-aware registry configuration
The installer SHALL write its configuration registry values (`DefaultFind`, `DefaultSort`, and `InstallDir`) under `SOFTWARE\Microsoft\coreutils` in `HKLM` for machine-scope installs and in `HKCU` for per-user installs, and remove them on uninstall of that scope.

#### Scenario: Machine-scope registry writes
- **WHEN** the installer completes a machine-scope install
- **THEN** `HKLM\SOFTWARE\Microsoft\coreutils` contains `InstallDir` set to the install path along with `DefaultFind` and `DefaultSort`

#### Scenario: Per-user registry writes
- **WHEN** the installer completes a per-user install
- **THEN** `HKCU\SOFTWARE\Microsoft\coreutils` contains `InstallDir` set to the install path along with `DefaultFind` and `DefaultSort`, and `HKLM` is not modified

#### Scenario: Scope-isolated registry cleanup on uninstall
- **WHEN** a per-user installation is uninstalled
- **THEN** `HKCU\SOFTWARE\Microsoft\coreutils` is removed and any `HKLM\SOFTWARE\Microsoft\coreutils` key is left intact

### Requirement: Scope-aware PATH management
The installer SHALL modify the machine `PATH` in `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` for machine-scope installs and the user `PATH` in `HKCU\Environment` for per-user installs, adding `<app>\bin` when the `addtopath` task is selected and removing entries under `<app>` when deselected or uninstalled.

#### Scenario: Machine-scope PATH insertion before System32
- **WHEN** the `addtopath` task is selected during a machine-scope install
- **THEN** `<app>\bin` is inserted before `%SystemRoot%\System32` (or `{sysnative}`) in the system `PATH`, preserving an existing entry position if it already preceded `System32`

#### Scenario: Per-user PATH with missing or empty Path value
- **WHEN** the `addtopath` task is selected during a per-user install and `HKCU\Environment\Path` does not exist or is empty
- **THEN** the installer creates `HKCU\Environment\Path` containing `<app>\bin` as `REG_EXPAND_SZ` without failing

#### Scenario: Per-user PATH with existing entries
- **WHEN** the `addtopath` task is selected during a per-user install and `HKCU\Environment\Path` already contains other entries
- **THEN** `<app>\bin` is prepended (or retains its existing position if already present) and duplicate entries under `<app>` are removed

#### Scenario: Per-user PATH cleanup on uninstall
- **WHEN** a per-user installation is uninstalled
- **THEN** all entries under `<app>` are removed from `HKCU\Environment\Path`, deleting the `Path` value if it becomes empty, succeeding without error if `Path` was already absent, and leaving `HKLM` `PATH` unmodified

### Requirement: Scope-aware PowerShell profile integration in installer
The installer SHALL disable the all-users PowerShell profile option during per-user installations and pass the active install scope (`Machine` or `User`) to the PowerShell integration script during install and uninstall.

#### Scenario: All-users PowerShell option disabled in user mode
- **WHEN** the installer runs in per-user mode on a system with MSI PowerShell installed
- **THEN** the "Install for all users" PowerShell integration radio option is disabled

#### Scenario: PowerShell script invoked with install scope
- **WHEN** the installer installs or uninstalls PowerShell integration
- **THEN** it invokes `pwsh-install.ps1` with `-InstallScope Machine` in machine mode and `-InstallScope User` in per-user mode
