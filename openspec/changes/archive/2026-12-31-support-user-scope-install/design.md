# Design

## Context

See `proposal.md` for motivation and scope, and `specs/windows-installer/spec.md` and `specs/scope-aware-runtime/spec.md` for normative requirements.

Today the repository assumes a machine-wide, administrator-only installation across four components:
- `coreutils.iss`: `PrivilegesRequired=admin` with no override allowed, `Root: HKLM` in `[Registry]`, `ModifyPath` writing only to `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`, and PowerShell profile integration invoking `pwsh-install.ps1` without scope context.
- `src/pwsh-install.ps1`: hardcoded `HKLM:\SOFTWARE\Microsoft\coreutils` (including `PowerShellProfiles`) and unconditional inclusion of system-wide MSI PowerShell profiles (`Get-MsiPwshProfilePaths`).
- `src/manager.rs`: hardcoded `HKEY_LOCAL_MACHINE` for `DisabledUtilities` and unconditional UAC self-elevation (`ShellExecuteW("runas")`) in `ensure_elevated` for `enable`/`disable`.
- `src/nthelpers.rs`: hardcoded `HKEY_LOCAL_MACHINE` lookup for `DefaultFind` and `DefaultSort`.

Inno Setup 7 (used by `build.ps1` and `.pipelines/templates/job-build-project.yml`) already supports dual-scope installers natively via `PrivilegesRequiredOverridesAllowed`, `{autopf}`, `HKA`, and `IsAdminInstallMode`.

## Goals / Non-Goals

**Goals:**
- Support both machine-scope (`/ALLUSERS`, default) and per-user (`/CURRENTUSER`, e.g., `winget install Microsoft.Coreutils --scope user`) installation from the same Inno Setup installer executable without breaking existing machine-scope installs or upgrades.
- Keep `SignedUninstaller` CI packaging (`.pipelines/templates/job-build-project.yml`) working without pipeline changes.
- Ensure per-user installations work end-to-end without elevation, including installation, `PATH` updates, PowerShell profile integration, `coreutils-manager` (`enable`/`disable`/`status`/`refresh`), `find`/`sort` default preferences, and uninstallation.

**Non-Goals:**
- Publishing or editing the WinGet manifest in `microsoft/winget-pkgs` (tracked in that repository after release).
- Changing how Windows resolves System `PATH` vs User `PATH` precedence in CMD (inherent OS behavior; documented as a caveat).
- Supporting per-user installs for arbitrary custom users other than the active user (`HKCU`).

## Decisions

### 1. Inno Setup Dual-Mode Override: `PrivilegesRequiredOverridesAllowed=dialog`
- **Choice**: Keep `PrivilegesRequired=admin` and add `PrivilegesRequiredOverridesAllowed=dialog` in `[Setup]`.
- **Rationale**: In Inno Setup 6/7, `dialog` enables both the interactive "Select Install Mode" dialog ("Install for all users" / "Install for me only") and the `/ALLUSERS` and `/CURRENTUSER` command-line flags used by WinGet (`--scope machine` / `--scope user`). Keeping `PrivilegesRequired=admin` preserves machine-scope as the default when no flag is passed in silent mode. Existing `DefaultDirName={autopf}\coreutils` already resolves to `%ProgramFiles%\coreutils` in admin mode and `%LOCALAPPDATA%\Programs\coreutils` in user mode.
- **Alternative considered**: `PrivilegesRequiredOverridesAllowed=commandline` — would support WinGet CLI flags only, forcing standalone interactive users to elevate even when they want a per-user install. Rejected per user preference for interactive parity.
- **CI / SignedUninstaller impact**: With `PrivilegesRequiredOverridesAllowed` enabled, Inno Setup's uninstaller manifest uses `asInvoker` and self-elevates only when uninstalling an administrative install; `IsAdminInstallMode` returns the installed mode during both install and uninstall. No `.pipelines/` changes are needed.

### 2. Scope-Aware Registry Hive (`HKA`) and `InstallDir` Marker
- **Choice**: Change all `[Registry]` entries in `coreutils.iss` from `Root: HKLM` to `Root: HKA` and add `InstallDir` (`ValueType: string; ValueData: "{app}"; Flags: uninsdeletekey`) under `SOFTWARE\Microsoft\coreutils`.
- **Rationale**: `HKA` automatically maps to `HKLM` in admin install mode and `HKCU` in user install mode. Recording `InstallDir` gives `coreutils-manager` an unambiguous signal to determine which scope owns the currently executing binary—even if both a machine-scope and a user-scope install coexist on the same machine, or if the user installed to a custom directory.
- **Timing note**: Inno Setup writes `[Registry]` entries during `ssInstall` before `CurStepChanged(ssPostInstall)` runs `CreateHardlinks` (`coreutils-manager refresh`), so `InstallDir` is already present when `coreutils-manager refresh` runs during installation.
- **Alternative considered**: Inferring scope solely by checking whether `app_dir` is under `%LOCALAPPDATA%` or whether `app_dir` is writable without elevation. Rejected because custom install paths (e.g., `D:\tools\coreutils`) or elevated shells running a user-scope binary would misclassify the scope.

### 3. Scope-Aware `ModifyPath` in `coreutils.iss`
- **Choice**: Branch on `IsAdminInstallMode` inside `ModifyPath(Install: Boolean)`:
  - **Machine mode (`IsAdminInstallMode = True`)**: Keep existing behavior against `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` (`Path`), raising an exception if system `PATH` cannot be read or parsed, and inserting `<app>\bin` before `%SystemRoot%\System32` / `{sysnative}`.
  - **User mode (`IsAdminInstallMode = False`)**: Target `HKCU\Environment` (`Path`).
    - Tolerate a missing or empty `Path` value (common on fresh Windows user profiles): on uninstall/remove, exit cleanly without error; on install, create `Path` with `<app>\bin` directly (avoiding the existing loop's 0-iteration bug when `PathsBefore` is empty).
    - When `PathsBefore` is non-empty on install, preserve an existing entry's index if `g_AppDirPath` is already present, otherwise prepend at index `0` and strip duplicate entries under `g_AppDirPath`.
    - Always write `Path` with `RegWriteExpandStringValue` (`REG_EXPAND_SZ`) so existing `%VAR%` entries in User `PATH` remain expandable.
    - On uninstall/remove, if removing `<app>` entries leaves `PathsAfter` empty (`Count = 0`), call `RegDeleteValue(HKCU, 'Environment', 'Path')` rather than leaving an empty `Path` value.
- **Task label**: Change `[Tasks]` `addtopath` description from `"Add to system &PATH"` to `"Add to &PATH"`.

### 4. PowerShell Profile Integration (`coreutils.iss` + `src/pwsh-install.ps1`)
- **Choice**:
  - In `coreutils.iss`:
    - Gate `g_PowerShellCanInstallForAllUsers` on `IsAdminInstallMode` (`IsAdminInstallMode and HasMsiPowerShell and (not HasMsixPowerShell)`), disabling the all-users radio option in user mode.
    - In `InstallPowerShellProfiles`, append `-InstallScope Machine` when `IsAdminInstallMode` is true and `-InstallScope User` otherwise—for both `Install` and `Uninstall` actions.
  - In `src/pwsh-install.ps1`:
    - Add `[ValidateSet('Machine', 'User')][string]$InstallScope = 'Machine'`.
    - Derive `$CoreutilsRegPath` and `$ProfilesRegPath` from `HKCU:` when `$InstallScope -eq 'User'` and `HKLM:` when `$InstallScope -eq 'Machine'`.
    - Validate that `-Action Install -Scope AllUsers` is rejected when `-InstallScope User` (note: check `$Action -eq 'Install'` so default `$Scope` does not break `-Action Uninstall` or `-Action Refresh`).
    - Only include `Get-MsiPwshProfilePaths` in `Get-ProfilePlan` and `Get-RefreshProfilePlan` when `$InstallScope -eq 'Machine'`.
    - In `Update-PowerShellProfile`, return `$true` immediately when `(!$Install -and $markerCount -eq 0)` so uninstall never rewrites or touches unrelated/unmodified user profiles.
- **Alternative considered**: Detecting scope inside `pwsh-install.ps1` by inspecting `IsAdmin`. Rejected because an elevated user uninstalling or refreshing a user-scope install would falsely look like admin/machine scope. Passing `-InstallScope` explicitly is deterministic.

### 5. Scope Detection & Privilege Handling in `coreutils-manager` (`src/manager.rs`)
- **Choice**:
  - Add `enum InstallScope { Machine, User }` with helpers for its registry hive (`HKEY_LOCAL_MACHINE` vs `HKEY_CURRENT_USER`) and PowerShell arg (`"Machine"` vs `"User"`).
  - Resolve scope once from `app_dir()` via `detect_install_scope(app_dir: &Path)`:
    - Query `REG_SZ` `InstallDir` from `HKCU\SOFTWARE\Microsoft\coreutils` and compare with `app_dir` using path normalization (`fs::canonicalize` when available, falling back to case-insensitive comparison with trailing slashes/backslashes and `\\?\` prefix stripped).
    - If it matches `HKCU`, return `InstallScope::User`.
    - Otherwise (matches `HKLM` or neither exists, e.g., legacy machine install or dev binary), return `InstallScope::Machine`.
  - Pass `scope` to `read_disabled_utilities`, `write_disabled_utilities`, `ensure_elevated`, and `sync_install`:
    - `ensure_elevated` returns `Ok(true)` immediately for `InstallScope::User` (no UAC prompt).
    - `sync_install` passes `-InstallScope <Machine|User>` when invoking `pwsh-install.ps1`.
- **Testability**: Factor pure helper functions (`paths_match` / `resolve_scope_from_dirs`) so unit tests in `src/manager.rs` can verify user match, machine match, case/trailing-slash/verbatim-prefix normalization, coexistence (both hives populated), and legacy fallback without mutating system registry keys.

### 6. `DefaultFind` and `DefaultSort` Resolution (`src/nthelpers.rs`)
- **Choice**: Introduce a helper `read_default_dword(value_name: *const u16) -> Option<u32>` that queries `HKEY_CURRENT_USER\SOFTWARE\Microsoft\coreutils\<value>` first; if `RegGetValueW` returns `0` (`ERROR_SUCCESS`), return `Some(val)` without checking `HKLM`; otherwise query `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\coreutils\<value>`. Both `default_find_is_nt()` and `default_sort_is_nt()` treat `Some(v)` as DOS when `v == 0` and GNU when `v != 0`, and `None` as DOS (`true`).
- **Rationale**: Zero filesystem I/O on the hot path of every ambiguous `find`/`sort` invocation, works identically for user-only and machine-only installs, and follows standard Windows `HKCU`-overrides-`HKLM` precedence—including allowing an explicit `HKCU` `0` to override an `HKLM` `1`.
- **Alternative considered**: Reading `InstallDir` to pick a single hive per binary. Rejected because it adds `current_exe` + registry string reads + path canonicalization to every ambiguous `find`/`sort` invocation for negligible benefit.

## Risks / Trade-offs

- **Windows `PATH` precedence in CMD (System `PATH` precedes User `PATH`)**: In per-user installs, Coreutils `<app>\bin` is added to `HKCU\Environment\Path`, which Windows appends *after* `HKLM` System `PATH` (including `C:\Windows\System32`). As a result, in CMD without PowerShell integration, built-ins residing in `System32` (`find.exe`, `sort.exe`, `hostname.exe`) will shadow the user-installed Coreutils binaries. → **Mitigation**: Document this Windows limitation clearly in `README.md` alongside the `--scope user` install command, noting that PowerShell 7.4+ integration still routes commands via `.cmd` shims and that machine-scope install is required for CMD shadowing of `System32` binaries.
- **Coexisting machine and user installations**: A user could install both scopes on the same machine. Inno Setup tracks each scope's Uninstall entry in its respective hive (`HKLM` vs `HKCU`), `coreutils-manager` isolates its hive via `InstallDir`, and `pwsh-install.ps1` isolates records via `-InstallScope`. However, both scopes write to the same `$PROFILE.CurrentUserCurrentHost` if CurrentUser PowerShell integration is enabled in both. → **Mitigation**: Acceptable and standard for PowerShell profiles (the latest install's `$MarkerLine` section replaces the previous snippet cleanly; uninstalling one scope leaves the other reinstallable).
- **Silent WinGet install PowerShell default**: In silent mode (`winget install --scope user --silent`), `InitializeWizard` selects `PWSH_SCOPE_CURRENTUSER` whenever PowerShell 7.4+ has a supported execution policy, which requires no admin rights and matches user expectations.

## Migration Plan

- **Upgrading existing machine-scope installs**: Machine-scope remains the default (`PrivilegesRequired=admin`). Upgrading an existing machine install writes `InstallDir` into `HKLM\SOFTWARE\Microsoft\coreutils`, keeping `coreutils-manager`, `pwsh-install.ps1`, and `find`/`sort` fully backwards-compatible.
- **WinGet manifest follow-up (external repo)**: Once a release containing these installer changes is published, update the `Microsoft.Coreutils` manifest in `microsoft/winget-pkgs` to list both `Scope: machine` and `Scope: user` installer entries (pointing to the same dual-scope Inno Setup `.exe` per architecture).
