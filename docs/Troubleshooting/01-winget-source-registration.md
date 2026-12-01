# WinGet Source Registration Failure — Diagnosis and Recovery

## Incident Overview

| Property | Details |
|---|---|
| Date | December 1, 2026 |
| System | ARGUS |
| Operating System | Windows 11 Pro |
| Affected Application | Windows Package Manager (WinGet) |
| Affected Account | ARGUS\LabAdmin |
| Error Code | 0x8A15000F |
| Incident Status | Resolved |

During routine application maintenance on ARGUS, Windows Package
Manager failed to enumerate available application upgrades when
executed under the dedicated administrative account.

The same operation completed successfully under the standard
user account, indicating that the failure was potentially related
to account-specific configuration or application registration
rather than a system-wide service disruption.

The objective was to identify and resolve the failure while
preserving the existing application configuration and
administrative account separation.

## Environment

- Host: ARGUS
- Platform: Windows 11 Pro
- PowerShell: 7.6.10
- WinGet: 1.29.380
- App Installer: 1.29.379.0
- Standard account: ARGUS\edwad
- Administrative account: ARGUS\LabAdmin

ARGUS maintains separate standard and administrative accounts
to support least-privilege administration.

Administrative operations are performed using LabAdmin rather
than granting persistent administrative privileges to the
primary user account.

## Initial Symptoms

The following command was executed to enumerate available
application upgrades:

```powershell
winget upgrade
```

The command completed successfully under the standard account
but returned the following errors under LabAdmin:

```text
Failed when searching source; results will not be included: winget
No installed package found matching input criteria.
```

A targeted package inventory query also failed:

```powershell
winget list --id Microsoft.PowerShell --exact
```

This established that the issue affected repository-dependent
operations rather than a single upgrade request.

## Diagnostic Investigation

### Account Context Verification

The active security identity was verified in both PowerShell
sessions:

```powershell
whoami
```

Results confirmed that the standard and elevated terminals
were operating under separate user identities.

| Session | Security Identity |
|---|---|
| Standard | ARGUS\edwad |
| Elevated | ARGUS\LabAdmin |

Both terminals displayed the same working directory:

```text
PS C:\Users\edwad>
```

The working directory did not identify the security context
of the running PowerShell process.

This distinction was important because Windows application
registration and configuration can be specific to the
authenticated user.

### Repository Configuration Comparison

The configured WinGet sources were examined under both
accounts:

```powershell
winget source list
```

Both accounts reported the same repository configuration.

| Source | Explicit |
|---|---|
| msstore | False |
| winget | False |
| winget-font | True |

No differences were identified in the configured source
names, endpoints, or explicit-source settings.

A targeted repository refresh was attempted:

```powershell
winget source update --name winget
```

Although the operation reported completion, subsequent
package queries continued to fail.

### Repository Isolation

A targeted search was performed against the WinGet
community repository:

```powershell
winget search --id Microsoft.PowerShell --exact --source winget
```

The command returned:

```text
Failed when opening source(s); try the 'source reset' command
if the problem persists.

0x8a15000f : Data required by the source is missing
```

Restricting the search to a single repository isolated the
failure to the WinGet source rather than the Microsoft
Store source.

### Diagnostic Log Analysis

WinGet environment information was retrieved:

```powershell
winget --info
```

The output identified the application version, package
information, configuration locations, and diagnostic
log directory.

Recent diagnostic logs were enumerated:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 5 Name, LastWriteTime, Length
```

The log corresponding to the failed repository search
was examined:

```powershell
Get-Content "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir\WinGet-2026-12-01-16-23-56.852.log"
```

Log analysis identified several significant events:

- The configured WinGet source was located successfully.
- The expected IndexDB application extension was not found.
- The repository source package was downloaded successfully.
- Package trust verification completed successfully.
- The package deployment operation reported successful completion.
- Subsequent extension and package discovery continued to fail.
- WinGet returned error 0x8A15000F.

Relevant diagnostic messages included:

```text
Did not find extension:
PFN = Microsoft.Winget.Source_8wekyb3d8bbwe, ID = IndexDB
```

```text
Package not found Microsoft.Winget.Source_8wekyb3d8bbwe
```

These findings redirected the investigation toward Windows
application package registration rather than repository
connectivity or download failures.

### Application Package Registration

The WinGet source package was queried independently
under both user accounts:

```powershell
Get-AppxPackage -Name Microsoft.Winget.Source
```

The standard account returned a valid package registration,
while the administrative account returned no results.

The system-wide registration inventory was then examined
from the elevated session:

```powershell
Get-AppxPackage -AllUsers -Name Microsoft.Winget.Source |
    Format-List Name, Version, PackageUserInformation, Status
```

The package was present on ARGUS but was registered only
to the standard user account.

| Account | Registration Before Repair |
|---|---|
| edwad | Installed |
| LabAdmin | Not registered |

The existing package reported the following properties:

| Property | Value |
|---|---|
| Name | Microsoft.Winget.Source |
| Version | 2026.1201.2114.29 |
| Architecture | Neutral |
| Package Family Name | Microsoft.Winget.Source_8wekyb3d8bbwe |
| Status | Ok |

## Root Cause Analysis

The confirmed operational cause was the absence of
Microsoft.Winget.Source package registration within
the LabAdmin user context.

Although the package existed on the system and was
registered to the standard account, WinGet could not
discover the required repository package and IndexDB
extension under the administrative account.

Identical repository configurations did not guarantee
identical application package registration states.

The underlying reason that automatic package deployment
reported success without establishing a discoverable
registration remains undetermined.

## Remediation

Rather than resetting all repositories or reinstalling
App Installer, a targeted repair was performed using
the existing package family name.

The following command was executed under LabAdmin:

```powershell
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.Winget.Source_8wekyb3d8bbwe
```

This registered the existing WinGet source package within
the affected user context.

The package was queried again:

```powershell
Get-AppxPackage -Name Microsoft.Winget.Source
```

The expected package information was returned with
a status of `Ok`.

![WinGet source package registration and targeted repair](../../screenshots/troubleshooting/01-winget-source-registration-repair.webp)

*Figure 1 — Original registration state, targeted remediation,
and successful package discovery under LabAdmin.*

## Post-Remediation Validation

### Package Registration Verification

The all-user package inventory was examined again:

```powershell
Get-AppxPackage -AllUsers -Name Microsoft.Winget.Source |
    Format-List Name, Version, PackageUserInformation, Status
```

Both user accounts were now listed as having the
package installed.

| Account | Before Repair | After Repair |
|---|---|---|
| edwad | Installed | Installed |
| LabAdmin | Not registered | Installed |

### Repository Search Verification

The previously failing targeted search was repeated:

```powershell
winget search --id Microsoft.PowerShell --exact --source winget
```

The command successfully returned the available
PowerShell package:

```text
Name       Id                    Version
----------------------------------------
PowerShell Microsoft.PowerShell  7.7.0.0
```

![WinGet registration and repository search validation](../../screenshots/troubleshooting/02-winget-source-repair-validation.webp)

*Figure 2 — Successful registration under both accounts
and restored repository search functionality.*

### Original Operation Verification

The original failing command was repeated:

```powershell
winget upgrade
```

WinGet successfully enumerated ten available application
upgrades under LabAdmin without reporting the previous
repository error.

The original incident was considered resolved.

## Related Application Maintenance Investigation

Following restoration of WinGet functionality, a targeted
PowerShell upgrade was attempted:

```powershell
winget upgrade --id Microsoft.PowerShell --exact --source winget
```

WinGet identified a newer version but prevented the
upgrade because the installation technologies differed.

This represented a separate application compatibility
issue rather than a recurrence of the repository failure.

### Installed Application Technology

Application package queries returned no PowerShell
registration under the tested user accounts.

The machine-wide application inventory was examined
through the Windows Registry:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
    Where-Object DisplayName -like 'PowerShell*' |
    Format-List DisplayName, DisplayVersion, InstallLocation, WindowsInstaller, UninstallString
```

The returned properties confirmed that the existing
PowerShell installation used Windows Installer (MSI).

### Available Installer Technology

Repository package metadata was examined:

```powershell
winget show --id Microsoft.PowerShell --exact --source winget
```

The available PowerShell 7.7.0 installer was identified
as an MSIX bundle.

An explicit MSI installer query was performed:

```powershell
winget show --id Microsoft.PowerShell --exact --source winget --installer-type msi
```

WinGet returned:

```text
No applicable installer found; see logs for more details.
```

| Property | Installed | Available |
|---|---|---|
| PowerShell Version | 7.6.10 | 7.7.0 |
| Installer Technology | MSI | MSIX |
| In-Place WinGet Upgrade | Blocked | Blocked |

### Maintenance Decision

PowerShell 7.6.10 was retained to preserve the existing
machine-wide administrative environment.

Migration to a different installation technology was
not considered necessary solely to obtain a newer
feature release.

Future supported maintenance releases and compatible
upgrade paths will be evaluated before introducing
changes to the host.

No application upgrades were installed during this
incident investigation.

## Security and Operational Considerations

- Administrative account separation was preserved.
- No repository-wide reset was required.
- No application reinstallation was required.
- No existing PowerShell installation was removed.
- No virtual machine configuration was modified.
- Machine-specific SID information was redacted from
  published screenshots.

The remediation was limited to the affected application
package registration.

## Lessons Learned

-# WinGet Source Registration Failure — Diagnosis and Recovery

## Incident Overview

| Property | Details |
|---|---|
| Date | December 1, 2026 |
| System | ARGUS |
| Operating System | Windows 11 Pro |
| Affected Application | Windows Package Manager (WinGet) |
| Affected Account | ARGUS\LabAdmin |
| Error Code | 0x8A15000F |
| Incident Status | Resolved |

During routine application maintenance on ARGUS, Windows Package
Manager failed to enumerate available application upgrades when
executed under the dedicated administrative account.

The same operation completed successfully under the standard
user account, indicating that the failure was potentially related
to account-specific configuration or application registration
rather than a system-wide service disruption.

The objective was to identify and resolve the failure while
preserving the existing application configuration and
administrative account separation.

## Environment

- Host: ARGUS
- Platform: Windows 11 Pro
- PowerShell: 7.6.10
- WinGet: 1.29.380
- App Installer: 1.29.379.0
- Standard account: ARGUS\edwad
- Administrative account: ARGUS\LabAdmin

ARGUS maintains separate standard and administrative accounts
to support least-privilege administration.

Administrative operations are performed using LabAdmin rather
than granting persistent administrative privileges to the
primary user account.

## Initial Symptoms

The following command was executed to enumerate available
application upgrades:

```powershell
winget upgrade
```

The command completed successfully under the standard account
but returned the following errors under LabAdmin:

```text
Failed when searching source; results will not be included: winget
No installed package found matching input criteria.
```

A targeted package inventory query also failed:

```powershell
winget list --id Microsoft.PowerShell --exact
```

This established that the issue affected repository-dependent
operations rather than a single upgrade request.

## Diagnostic Investigation

### Account Context Verification

The active security identity was verified in both PowerShell
sessions:

```powershell
whoami
```

Results confirmed that the standard and elevated terminals
were operating under separate user identities.

| Session | Security Identity |
|---|---|
| Standard | ARGUS\edwad |
| Elevated | ARGUS\LabAdmin |

Both terminals displayed the same working directory:

```text
PS C:\Users\edwad>
```

The working directory did not identify the security context
of the running PowerShell process.

This distinction was important because Windows application
registration and configuration can be specific to the
authenticated user.

### Repository Configuration Comparison

The configured WinGet sources were examined under both
accounts:

```powershell
winget source list
```

Both accounts reported the same repository configuration.

| Source | Explicit |
|---|---|
| msstore | False |
| winget | False |
| winget-font | True |

No differences were identified in the configured source
names, endpoints, or explicit-source settings.

A targeted repository refresh was attempted:

```powershell
winget source update --name winget
```

Although the operation reported completion, subsequent
package queries continued to fail.

### Repository Isolation

A targeted search was performed against the WinGet
community repository:

```powershell
winget search --id Microsoft.PowerShell --exact --source winget
```

The command returned:

```text
Failed when opening source(s); try the 'source reset' command
if the problem persists.

0x8a15000f : Data required by the source is missing
```

Restricting the search to a single repository isolated the
failure to the WinGet source rather than the Microsoft
Store source.

### Diagnostic Log Analysis

WinGet environment information was retrieved:

```powershell
winget --info
```

The output identified the application version, package
information, configuration locations, and diagnostic
log directory.

Recent diagnostic logs were enumerated:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 5 Name, LastWriteTime, Length
```

The log corresponding to the failed repository search
was examined:

```powershell
Get-Content "$env:LOCALAPPDATA\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir\WinGet-2026-12-01-16-23-56.852.log"
```

Log analysis identified several significant events:

- The configured WinGet source was located successfully.
- The expected IndexDB application extension was not found.
- The repository source package was downloaded successfully.
- Package trust verification completed successfully.
- The package deployment operation reported successful completion.
- Subsequent extension and package discovery continued to fail.
- WinGet returned error 0x8A15000F.

Relevant diagnostic messages included:

```text
Did not find extension:
PFN = Microsoft.Winget.Source_8wekyb3d8bbwe, ID = IndexDB
```

```text
Package not found Microsoft.Winget.Source_8wekyb3d8bbwe
```

These findings redirected the investigation toward Windows
application package registration rather than repository
connectivity or download failures.

### Application Package Registration

The WinGet source package was queried independently
under both user accounts:

```powershell
Get-AppxPackage -Name Microsoft.Winget.Source
```

The standard account returned a valid package registration,
while the administrative account returned no results.

The system-wide registration inventory was then examined
from the elevated session:

```powershell
Get-AppxPackage -AllUsers -Name Microsoft.Winget.Source |
    Format-List Name, Version, PackageUserInformation, Status
```

The package was present on ARGUS but was registered only
to the standard user account.

| Account | Registration Before Repair |
|---|---|
| edwad | Installed |
| LabAdmin | Not registered |

The existing package reported the following properties:

| Property | Value |
|---|---|
| Name | Microsoft.Winget.Source |
| Version | 2026.1201.2114.29 |
| Architecture | Neutral |
| Package Family Name | Microsoft.Winget.Source_8wekyb3d8bbwe |
| Status | Ok |

## Root Cause Analysis

The confirmed operational cause was the absence of
Microsoft.Winget.Source package registration within
the LabAdmin user context.

Although the package existed on the system and was
registered to the standard account, WinGet could not
discover the required repository package and IndexDB
extension under the administrative account.

Identical repository configurations did not guarantee
identical application package registration states.

The underlying reason that automatic package deployment
reported success without establishing a discoverable
registration remains undetermined.

## Remediation

Rather than resetting all repositories or reinstalling
App Installer, a targeted repair was performed using
the existing package family name.

The following command was executed under LabAdmin:

```powershell
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.Winget.Source_8wekyb3d8bbwe
```

This registered the existing WinGet source package within
the affected user context.

The package was queried again:

```powershell
Get-AppxPackage -Name Microsoft.Winget.Source
```

The expected package information was returned with
a status of `Ok`.

![WinGet source package registration and targeted repair](../../screenshots/troubleshooting/01-winget-source-registration-repair.png)

*Figure 1 — Original registration state, targeted remediation,
and successful package discovery under LabAdmin.*

## Post-Remediation Validation

### Package Registration Verification

The all-user package inventory was examined again:

```powershell
Get-AppxPackage -AllUsers -Name Microsoft.Winget.Source |
    Format-List Name, Version, PackageUserInformation, Status
```

Both user accounts were now listed as having the
package installed.

| Account | Before Repair | After Repair |
|---|---|---|
| edwad | Installed | Installed |
| LabAdmin | Not registered | Installed |

### Repository Search Verification

The previously failing targeted search was repeated:

```powershell
winget search --id Microsoft.PowerShell --exact --source winget
```

The command successfully returned the available
PowerShell package:

```text
Name       Id                    Version
----------------------------------------
PowerShell Microsoft.PowerShell  7.7.0.0
```

![WinGet registration and repository search validation](../../screenshots/troubleshooting/02-winget-source-repair-validation.png)

*Figure 2 — Successful registration under both accounts
and restored repository search functionality.*

### Original Operation Verification

The original failing command was repeated:

```powershell
winget upgrade
```

WinGet successfully enumerated ten available application
upgrades under LabAdmin without reporting the previous
repository error.

The original incident was considered resolved.

## Related Application Maintenance Investigation

Following restoration of WinGet functionality, a targeted
PowerShell upgrade was attempted:

```powershell
winget upgrade --id Microsoft.PowerShell --exact --source winget
```

WinGet identified a newer version but prevented the
upgrade because the installation technologies differed.

This represented a separate application compatibility
issue rather than a recurrence of the repository failure.

### Installed Application Technology

Application package queries returned no PowerShell
registration under the tested user accounts.

The machine-wide application inventory was examined
through the Windows Registry:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
    Where-Object DisplayName -like 'PowerShell*' |
    Format-List DisplayName, DisplayVersion, InstallLocation, WindowsInstaller, UninstallString
```

The returned properties confirmed that the existing
PowerShell installation used Windows Installer (MSI).

### Available Installer Technology

Repository package metadata was examined:

```powershell
winget show --id Microsoft.PowerShell --exact --source winget
```

The available PowerShell 7.7.0 installer was identified
as an MSIX bundle.

An explicit MSI installer query was performed:

```powershell
winget show --id Microsoft.PowerShell --exact --source winget --installer-type msi
```

WinGet returned:

```text
No applicable installer found; see logs for more details.
```

| Property | Installed | Available |
|---|---|---|
| PowerShell Version | 7.6.10 | 7.7.0 |
| Installer Technology | MSI | MSIX |
| In-Place WinGet Upgrade | Blocked | Blocked |

### Maintenance Decision

PowerShell 7.6.10 was retained to preserve the existing
machine-wide administrative environment.

Migration to a different installation technology was
not considered necessary solely to obtain a newer
feature release.

Future supported maintenance releases and compatible
upgrade paths will be evaluated before introducing
changes to the host.

No application upgrades were installed during this
incident investigation.

## Security and Operational Considerations

- Administrative account separation was preserved.
- No repository-wide reset was required.
- No application reinstallation was required.
- No existing PowerShell installation was removed.
- No virtual machine configuration was modified.
- Machine-specific SID information was redacted from
  published screenshots.

The remediation was limited to the affected application
package registration.

## Lessons Learned

- An identical terminal working directory does not
  establish an identical security identity.
- Windows application package registration can differ
  between user accounts on the same system.
- Identical repository configurations do not guarantee
  identical repository functionality.
- Diagnostic logs can distinguish connectivity failures
  from local application registration failures.
- Successful package deployment messages do not eliminate
  the need for functional validation.
- Registry-based application inventory can identify
  traditional Windows installation technologies.
- Package availability does not guarantee compatibility
  with an existing installation.
- Targeted remediation reduces unnecessary configuration
  changes and operational risk.
- Successful troubleshooting does not require proceeding
  with an optional software upgrade.

## Final Status

| Component | Status |
|---|---|
| WinGet Source Registration | Restored |
| Administrative Repository Access | Verified |
| Package Search | Verified |
| Upgrade Enumeration | Verified |
| Existing PowerShell Installation | Preserved |
| Original Incident | Resolved |
| Automatic Registration Failure Mechanism | Undetermined |

ARGUS remains operational with its existing PowerShell
installation and restored WinGet functionality under
both standard and administrative user accounts. An identical terminal working directory does not
  establish an identical security identity.
- Windows application package registration can differ
  between user accounts on the same system.
- Identical repository configurations do not guarantee
  identical repository functionality.
- Diagnostic logs can distinguish connectivity failures
  from local application registration failures.
- Successful package deployment messages do not eliminate
  the need for functional validation.
- Registry-based application inventory can identify
  traditional Windows installation technologies.
- Package availability does not guarantee compatibility
  with an existing installation.
- Targeted remediation reduces unnecessary configuration
  changes and operational risk.
- Successful troubleshooting does not require proceeding
  with an optional software upgrade.

## Final Status

| Component | Status |
|---|---|
| WinGet Source Registration | Restored |
| Administrative Repository Access | Verified |
| Package Search | Verified |
| Upgrade Enumeration | Verified |
| Existing PowerShell Installation | Preserved |
| Original Incident | Resolved |
| Automatic Registration Failure Mechanism | Undetermined |

ARGUS remains operational with its existing PowerShell
installation and restored WinGet functionality under
both standard and administrative user accounts.