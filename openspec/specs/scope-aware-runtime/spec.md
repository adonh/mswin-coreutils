# scope-aware-runtime Specification

## Purpose

Defines scope-aware runtime behavior for `coreutils-manager`, `pwsh-install.ps1`, and `find`/`sort` default flavor resolution so per-user and machine-scope installations read and write their own registry hives and operate without administrator elevation in user scope.

## Requirements

### Requirement: Install scope detection in coreutils-manager
`coreutils-manager` SHALL determine whether the running installation is user-scoped or machine-scoped by comparing its resolved install directory against `InstallDir` in `HKCU\SOFTWARE\Microsoft\coreutils` and `HKLM\SOFTWARE\Microsoft\coreutils`, defaulting to machine-scoped when neither matches (preserving legacy machine installations).

#### Scenario: User-scoped install detected via HKCU InstallDir
- **WHEN** `coreutils-manager` runs from a directory matching `HKCU\SOFTWARE\Microsoft\coreutils\InstallDir`
- **THEN** it operates in user scope using `HKCU\SOFTWARE\Microsoft\coreutils`

#### Scenario: Machine-scoped install detected via HKLM InstallDir
- **WHEN** `coreutils-manager` runs from a directory matching `HKLM\SOFTWARE\Microsoft\coreutils\InstallDir`
- **THEN** it operates in machine scope using `HKLM\SOFTWARE\Microsoft\coreutils`

#### Scenario: Legacy install without InstallDir defaults to machine scope
- **WHEN** `coreutils-manager` runs from a directory that does not match `InstallDir` in `HKCU` or `HKLM`
- **THEN** it defaults to machine scope using `HKLM\SOFTWARE\Microsoft\coreutils`

### Requirement: Scope-aware privilege handling and registry storage in coreutils-manager
`coreutils-manager` SHALL read and write `DisabledUtilities` in the detected scope's registry hive, skip UAC elevation when operating in user scope, require administrator elevation for `enable`/`disable` in machine scope, and pass the active install scope to `pwsh-install.ps1`.

#### Scenario: User-scope enable or disable without UAC elevation
- **WHEN** a non-administrator runs `coreutils-manager disable ls` or `coreutils-manager enable ls` from a user-scoped installation
- **THEN** it updates `HKCU\SOFTWARE\Microsoft\coreutils\DisabledUtilities`, updates hardlinks in the user install directory, and refreshes PowerShell profiles with `-InstallScope User` without requesting UAC elevation

#### Scenario: Machine-scope enable or disable retains elevation
- **WHEN** a non-administrator runs `coreutils-manager disable ls` from a machine-scoped installation
- **THEN** it self-elevates via UAC (or fails with an administrator-required error when `--no-elevate` is set) and updates `HKLM\SOFTWARE\Microsoft\coreutils\DisabledUtilities`

#### Scenario: Status reflects the active install scope
- **WHEN** a user runs `coreutils-manager status` from a user-scoped installation
- **THEN** the enabled/disabled status reflects `HKCU\SOFTWARE\Microsoft\coreutils\DisabledUtilities`

### Requirement: Scope-aware PowerShell profile script
`pwsh-install.ps1` SHALL accept `-InstallScope` (`Machine` or `User`, defaulting to `Machine`), store and read `DisabledUtilities` and `PowerShellProfiles` under `HKCU:` for `User` and `HKLM:` for `Machine`, reject `-Action Install -Scope AllUsers` under `-InstallScope User`, and omit system-wide MSI PowerShell profiles under `-InstallScope User`.

#### Scenario: User-scope install updates only current user profile and HKCU
- **WHEN** `pwsh-install.ps1` runs with `-Action Install -Scope CurrentUser -InstallScope User -CmdDir <dir>`
- **THEN** it reads `DisabledUtilities` from `HKCU\SOFTWARE\Microsoft\coreutils`, updates only the current user's PowerShell profile, records the profile path under `HKCU\SOFTWARE\Microsoft\coreutils\PowerShellProfiles`, and does not modify system-wide MSI PowerShell profiles or `HKLM`

#### Scenario: User-scope install rejects AllUsers scope
- **WHEN** `pwsh-install.ps1` runs with `-Action Install -Scope AllUsers -InstallScope User`
- **THEN** it fails with an error without modifying any profiles or registry keys

#### Scenario: Uninstall skips profiles without a coreutils section
- **WHEN** `pwsh-install.ps1` runs with `-Action Uninstall` and a candidate PowerShell profile contains no coreutils section markers
- **THEN** it leaves that profile file untouched without rewriting or deleting it

#### Scenario: User-scope refresh updates only HKCU-recorded and current user profiles
- **WHEN** `pwsh-install.ps1` runs with `-Action Refresh -InstallScope User -CmdDir <dir>`
- **THEN** it reads `DisabledUtilities` from `HKCU` and refreshes only `HKCU`-recorded profiles and the current user's profile without accessing system-wide MSI PowerShell profiles

### Requirement: Scope-aware default find and sort flavor resolution
When `find` or `sort` receives an ambiguous invocation, it SHALL resolve `DefaultFind` or `DefaultSort` by checking `HKCU\SOFTWARE\Microsoft\coreutils` first, falling back to `HKLM\SOFTWARE\Microsoft\coreutils` only when the `HKCU` value is absent, and defaulting to DOS flavor (`0`) when neither hive defines the value.

#### Scenario: User-scope preference in HKCU takes effect
- **WHEN** `HKCU\SOFTWARE\Microsoft\coreutils\DefaultFind` is set to `1` and `HKLM` has no `DefaultFind` value
- **THEN** an ambiguous `find` invocation uses GNU `find`

#### Scenario: Explicit HKCU DOS preference overrides HKLM GNU preference
- **WHEN** `HKCU\SOFTWARE\Microsoft\coreutils\DefaultSort` is set to `0` and `HKLM\SOFTWARE\Microsoft\coreutils\DefaultSort` is set to `1`
- **THEN** an ambiguous `sort` invocation uses DOS `sort`

#### Scenario: Machine-scope preference in HKLM applies when HKCU value is absent
- **WHEN** `HKCU\SOFTWARE\Microsoft\coreutils\DefaultFind` does not exist and `HKLM\SOFTWARE\Microsoft\coreutils\DefaultFind` is set to `1`
- **THEN** an ambiguous `find` invocation uses GNU `find`
