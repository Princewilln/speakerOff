# ATAudio

ATAudio blocks monitor/display playback while installed. It selects the best active headset for all Windows audio roles. Without a headset it temporarily uses a non-monitor endpoint, such as laptop speakers; the watcher promotes a headset as soon as it connects.

This complements monitor DDC/CI muting: DDC changes the physical monitor, while ATAudio changes Windows endpoint routing—the missing behavior in the earlier scripts.

## Supported environment

- Windows 10/11, 64-bit, Windows PowerShell 5.1
- Runs in the signed-in user's session; no external modules, NuGet packages, or internet access
- Headsets and monitor endpoints selected with configurable, case-insensitive friendly-name patterns

The script uses Microsoft's built-in MMDevice interfaces and the Windows policy-config COM interface. The latter is widely used but is not a formally documented public deployment API, so validate each Windows feature release in your pilot ring.

## Single-user use

Run without elevation:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ATAudio.ps1 -Action Audit
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ATAudio.ps1 -Action Enforce
```

`Audit` is read-only. `Enforce` always blocks active monitor audio. Without a headset, it uses a non-monitor playback device temporarily. Logs and rollback state are stored in `%LOCALAPPDATA%\ATAudio`.

## Local installation

From an elevated Windows PowerShell prompt:

```powershell
.\Install-ATAudio.ps1
```

Installation copies the runtime to `%ProgramFiles%\ATAudio` and creates `\ATAudio\ATAudio-Enforce`. The task runs a lightweight device-change watcher in each interactive user's context because Windows default audio routing is per-user. It enforces at logon, shortly after audio device arrival/removal, and every five minutes as a recovery check. Re-running installation is supported.

## Microsoft Intune / MDM deployment

Package this folder as a Win32 app. Use 64-bit Windows PowerShell:

- Install: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-ATAudio.ps1 -NoImmediateRun`
- Uninstall: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Uninstall-ATAudio.ps1`
- Install behavior: System
- Detection script: `Detect-ATAudio.ps1` (run as 64-bit)
- Device restart: No specific action

The SYSTEM installation only stages the files/task. Enforcement occurs in the signed-in user's interactive token. This is required; running endpoint selection directly as SYSTEM changes the wrong audio session.

Pilot with representative USB, Bluetooth, dock, and softphone combinations. Teams and Zoom can retain app-specific device selections; centrally configure them to use the Windows default device/default communications device rather than a named monitor endpoint.

## Uninstall and recovery

Run `Uninstall-ATAudio.ps1` in the affected user's interactive session, elevated when removing the machine install. It makes endpoints hidden by ATAudio visible again and restores the previous multimedia default when that endpoint still exists, then removes the task/files. If uninstall is initiated as SYSTEM, run this once for each affected user before removing the package:

```powershell
& "$env:ProgramFiles\ATAudio\ATAudio.ps1" -Action Restore
```

If rollback state is unavailable, Windows Sound settings can show a re-enabled endpoint after running `ATAudio.ps1 -Action Restore` only when state exists; otherwise Device Manager/Sound settings can enable it manually. ATAudio never disables an audio driver or PnP device.

## Tests and exit behavior

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tests\ATAudio.Tests.ps1
```

The suite parses every script and performs a read-only live endpoint audit. Review `%LOCALAPPDATA%\ATAudio\Logs` during pilots.

## Operational edge cases

- A headset connected after logon is selected by the installed device-change watcher, normally within a few seconds of Windows publishing the device event.
- Multiple headsets are ordered by the preferred-name list, then by friendly name. Customize `PreferredHeadsetPattern` at invocation for corporate standards.
- Bluetooth hands-free and stereo endpoints can both appear. Put the corporate-preferred endpoint name first in `PreferredHeadsetPattern`; validate microphone policy separately because this package changes playback only.
- Monitor endpoints remain blocked even when no replacement endpoint is active; this is intentional call-center policy.
- Application-specific Teams/Zoom selections can override Windows defaults. Set those apps to follow system defaults via their supported policy/configuration.
