# Payload directories

Every payload directory is a flat folder under `C:\ProgramData\ManagedState`. A file dropped in
one becomes a payload; there is no manifest, no registration and no ordering file.

## The nine directories

| Directory | Payload type | Runs as | Elevated | Once | Deleted after run |
|---|---|---|---|---|---|
| `boot-once` | `BootOnce` | Service account (`LocalSystem`) | yes | yes | yes, on success |
| `boot-every` | `BootEvery` | Service account (`LocalSystem`) | yes | no | no |
| `login-window` | `LoginWindow` | Service account (`LocalSystem`) | yes | no | no |
| `login-once` | `LoginOnce` | Signed-in user | no | yes, per user | no |
| `login-every` | `LoginEvery` | Signed-in user | no | no | no |
| `login-privileged-once` | `LoginPrivilegedOnce` | Service account (`LocalSystem`) | yes | yes, **per machine** | no |
| `login-privileged-every` | `LoginPrivilegedEvery` | Service account (`LocalSystem`) | yes | no | no |
| `on-demand` | `OnDemand` | Signed-in user | no | no | no |
| `on-demand-privileged` | `OnDemandPrivileged` | Service account (`LocalSystem`) | yes | no | no |

"Runs as signed-in user" means StartSet launches the payload into that user's desktop session — see
[Windows Session Model](Windows-Session-Model). Everything else runs in the service's own
`LocalSystem` context in session 0 (or, when you invoke the CLI by hand, in whatever context you
invoked it from).

The per-machine tracking of `login-privileged-once` is a deliberate consequence of how the
tracker is selected: the engine uses a per-user ledger only for payload types flagged as user
context (`login-once`, `login-every`, `on-demand`). `login-privileged-once` is not one of them, so
it is recorded in `runonce-system.json` and fires **once per machine**, not once per user. This
differs from outset — see [Coming From Outset](Coming-From-Outset).

## Supporting directories and files

| Path | Contents |
|---|---|
| `share\` | Run-once ledgers, `checksums.yaml`, and a general-purpose shared data directory |
| `share\runonce-system.json` | Run-once ledger for system-context once payloads |
| `share\runonce-<username>.json` | Run-once ledger for one user's `login-once` payloads |
| `share\checksums.yaml` | Recorded SHA256 checksums, used when `checksum_validation` is on |
| `Config.yaml` | Legacy configuration, read only — see [Configuration](Configuration) |
| `triggers\` | Trigger files; the only folder standard users can create files in |
| `quarantine\<timestamp>\` | Files moved aside when the service first locked an open folder |
| `logs\` | Day-nested session logs — see [Logging and Reporting](Logging-and-Reporting) |
| `logs\installs\` | Verbose `msiexec /l*v` logs from `.msi` payloads |
| `reports\` | Machine-readable `sessions.json`, `events.json`, `items.json`, `run.log` |

## What counts as a payload

Discovery is `Directory.GetFiles(directory)` — **top level only**. Subdirectories are not walked.
A script tucked into `login-every\MyApp\Setup.ps1` will never run and nothing will report it as
missing; this is the single most common cause of "the package installed but nothing happened".

A file is a payload only if its extension is in `allowed_extensions`, which defaults to:

| Extension | Handled by |
|---|---|
| `.ps1` | PowerShell processor — `pwsh` if present, otherwise Windows PowerShell |
| `.cmd`, `.bat` | `cmd.exe /c` |
| `.exe` | started directly |
| `.msi` | `msiexec /i … /qn /norestart /l*v` |
| `.msix` | `Add-AppxPackage -ForceApplicationShutdown` |

Anything else in the directory is ignored silently — including `.txt` notes, `.json` sidecars and
`.psm1` modules. If you need a module alongside a script, keep it outside the payload directory
and load it by absolute path.

## Execution order

Within one directory, payloads run **sequentially in case-insensitive alphabetical order by
filename**. Number your files if order matters:

```text
10-Set-Registry.ps1
20-Map-Drives.ps1
90-Cleanup.ps1
```

`parallel_execution` exists as a configuration key but is not implemented; setting it logs a
warning and execution stays sequential.

Across directories, the order is fixed by the trigger — see [Architecture](Architecture).

## Run-once semantics

For `boot-once`, `login-once` and `login-privileged-once`, the engine consults the ledger before
running a payload, and records it afterwards:

- The ledger key is the **lowercased filename**, not the full path. Moving a script between
  payload directories does not make it run again.
- Only a **successful** run is recorded, and `HasExecuted` returns the recorded `success` value —
  so a payload that failed will be retried on the next trigger.
- The recorded SHA256 is compared on every check. **Editing a script makes it run again**, which
  is how you re-issue a once payload without touching the ledger.
- A filename listed in `overrides` bypasses the check entirely and runs every time.
- `boot-once` payloads are additionally **deleted from disk** after a successful run.

`managedstatekeeper list --show-executed` shows the current state; `remove --clear-runonce` and
`remove-override --clear-runonce` clear ledger entries. See [CLI Reference](CLI-Reference).

## Permissions

The installer and the service make `C:\ProgramData\ManagedState` writable only by Administrators and
SYSTEM, with read access for Users and no inheritance from `ProgramData`. The exception is
`triggers\`, where Users can also create files.

Every payload, in every directory, is checked before it runs:

- each folder from the file up to the data root is writable only by Administrators, SYSTEM or
  TrustedInstaller;
- so is the file itself;
- and none of them is a link.

Otherwise the payload is skipped, and the log says
`Not run: ... Payloads must be writable only by Administrators and SYSTEM`. Files owned by an
individual account are given to Administrators automatically. To see who can write a file:

```powershell
icacls 'C:\ProgramData\ManagedState\boot-every\Configure-Firewall.ps1'
```

The first time the service locks a folder that was open before, it moves any file in it that is not
owned by an administrator to `quarantine\<timestamp>\` and logs it. Nothing is deleted.

## Trigger files

Five sentinel files ask the running service to do something. The service watches the root of
`C:\ProgramData\ManagedState` and its `triggers\` folder for `.startset.*`, acts on creation, then
deletes the file. A standard user can create files only in `triggers\`, where only
`.startset.ondemand` and `.startset.login` are honoured. The others run payloads as SYSTEM or change
what the service does, so they are honoured only in the root; one in `triggers\` is deleted and
logged.

| File | Effect |
|---|---|
| `.startset.ondemand` | Run `on-demand` payloads |
| `.startset.login` | Run `login-once` and `login-every` payloads now, in the signed-in user's session |
| `.startset.ondemand-privileged` | Run `on-demand-privileged` payloads |
| `.startset.login-privileged` | Run `login-privileged-once` and `login-privileged-every` payloads now, as SYSTEM |
| `.startset.cleanup` | Delete the trigger files |

Content is irrelevant; existence is the signal.

```powershell
New-Item -ItemType File 'C:\ProgramData\ManagedState\.startset.ondemand' -Force
```

Existing trigger files are also processed once when the service starts, so one dropped while the
service was stopped is not lost.

`login-privileged-every` runs at **every** logon with no trigger file needed. Only the `-once`
half is gated by `.startset.login-privileged`.
