Disable real time protection in Virus & threat protection for 1st time when u run this script to patch the root

# BlueStacks-Magisk-Persist

Persistent **Magisk** root on **BlueStacks Desktop** - it starts by itself after every
start or restart, and BlueStacks' own settings (CPU / RAM / FPS, "Restart now") keep working.

BlueStacks has no `boot.img`, so the normal Magisk install method does not work. This project
uses Magisk's official *emulator setup* (`avd_setup.sh`) and adds a small boot service to the
emulator, so you do not have to run that setup by hand after each boot.

> Tested on: **BlueStacks 16.0.4.1016 "Polar" (Android 16 beta)**, Windows, instance `Baklava64`,
> with **Magisk 31.1**. Other BlueStacks versions are untested. Use at your own risk.

## What you get
- Magisk 31.1 running after every boot (Home, Superuser and Modules tabs work)
- Zygisk through the **ReZygisk** module (see below)
- Settings -> Performance -> **Restart now** works
- Optional: no "Abnormal state" warning in the Magisk app

## Requirements
1. Windows with PowerShell 5.1 or newer. Everything needed is bundled in `files/`, so no download is
   required (the installer only downloads from GitHub if a bundled file is missing or corrupted).
2. BlueStacks installed. In BlueStacks: **Settings -> Advanced -> Android Debug Bridge** enabled.
3. **Root access enabled for the instance**, and the instance disk `Root.vhd` must be writable
   (type `Normal`, not `Readonly`, in the instance's `.bstk` file). The installer checks that
   the emulator gives root and stops with a message if not.
4. Recommended: **back up your `Root.vhd`** (in `C:\ProgramData\BlueStacks_*\Engine\<instance>\`)
   before you start.

## Install
1. Start BlueStacks and wait until Android is loaded.
2. Download this repo (or the zip) and run in PowerShell:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-Magisk.ps1
   ```
   Options: `-Port 5555` (ADB port, normally auto-detected), `-BlueStacksDir "C:\Program Files\BlueStacks_xxx"`,
   `-NoHideSu` (see "The warning" below).
3. **Restart BlueStacks.** About 30-60 seconds after Android is up, Magisk starts by itself.
   The screen flickers once - that is Android's interface restarting during Magisk setup.
4. Check: `.\Install-Magisk.ps1 -Status`

## Zygisk (modules that need it)
Magisk's built-in Zygisk did not start on this BlueStacks build. The **ReZygisk** module worked,
so its release zip is bundled (`files/ReZygisk-v1.0.0-release.zip`) and the installer copies it
into the emulator's *Download* folder. After the first restart, once Magisk is up:

1. Magisk -> **Modules** -> **Install from storage** -> *Download* -> `ReZygisk-v1.0.0-release.zip`
2. Restart BlueStacks once more. Magisk Home should now show Zygisk **Enabled**.
3. Keep Magisk's own **Zygisk** switch (Settings) **off** - ReZygisk replaces it.

Use `-SkipReZygisk` if you do not want the zip copied. ReZygisk is a separate project
(The PerformanC Organization, AGPL-3.0) - see `THIRD_PARTY_NOTICES.md`.

## How it works
- `Install-Magisk.ps1` downloads the official APK (pinned, SHA-256 checked) and the matching
  `avd_setup.sh` from the Magisk v31.1 tag (SHA-256 checked), extracts the same files that
  `./build.py emulator` pushes, installs the app, and copies everything to `/data/adb/mauto`.
- It adds two tiny files to the emulator's `/system`: `/system/etc/magiskauto.sh` and
  `/system/etc/init/magisk_auto.rc`. These are written from inside the running emulator, so
  `Root.vhd` is not edited from Windows. They persist because `Root.vhd` is writable.
- At every boot, `magisk_auto.rc` starts the script once Android reports boot complete. It runs
  `avd_setup.sh`, waits for Magisk, adds a grant for the Magisk app itself, and (unless
  `-NoHideSu`) hides BlueStacks' `su`.
- The script uses `umask 000`. Without it, init creates `/sbin/.magisk` root-only and the Magisk
  app cannot reach the daemon (it then shows "Not Installed" and no Superuser/Modules tabs).

## The warning ("Abnormal state: a su binary not from Magisk")
BlueStacks ships its own `su` (`/system/xbin/bstk/su`). The Magisk app complains about it. By
default the boot script mounts an empty folder over `/system/xbin/bstk` (only the `su` file lives
there) after Magisk is up, so the warning does not appear.
- After the hide, the BlueStacks `su` is not reachable. Use Magisk's: `adb shell "/sbin/su -c id"`
  (grant **Shell** in Magisk -> Superuser).
- To turn the hide off without reinstalling: `adb shell "/sbin/su -c 'rm /data/adb/mauto/hidesu'"`
  then restart. Or install with `-NoHideSu`.
- If some BlueStacks feature stops working after the hide, turn it off as above.

## Limitations / security notes
- Magisk comes up 30-60 s after boot (it needs Android's package manager), not instantly, and
  Android's UI restarts once while it does.
- `/sbin/.magisk` is world-accessible because of the `umask` above. Root requests still need your
  approval in Magisk -> Superuser, but this is weaker than a normal device setup. Use on emulators
  you control.
- A BlueStacks update can replace `Root.vhd`/`/system`; re-run the installer afterwards.
- `Root.vhd` must stay writable. Setting it to `Readonly` discards the boot files.
- Not affiliated with BlueStacks or the Magisk project.

## Troubleshooting
```powershell
.\Install-Magisk.ps1 -Status
```
shows the Magisk version and the end of `/data/adb/mauto/boot.log`.
- "Not Installed" and no tabs: `/sbin/.magisk` permissions - check that `boot.log` exists and the
  script in `/system/etc/magiskauto.sh` contains `umask 000`.
- No boot.log at all: `/system/etc/init/magisk_auto.rc` is missing - the `/system` write did not
  persist; check `Root.vhd` type and re-run the installer.

## Uninstall
```powershell
powershell -ExecutionPolicy Bypass -File .\Uninstall-Magisk.ps1
```
Removes the boot service and the staged files. The Magisk app and your modules are kept.
Restart BlueStacks afterwards.

## Bundled files (`files/`)
| File | What | SHA-256 |
|---|---|---|
| `Magisk-v31.1.apk` | Official Magisk 31.1 release, unmodified | `89CEFAC0A318AFA39FB3880C45C87B036C05BC1EBF02A7A715B7F8D7C26AC6E7` |
| `avd_setup.sh` | Magisk's emulator setup script from the v31.1 tag, unmodified | `B5735BE0111720912F5D92F0F73661E72F88E7558ECEB0B800EEB7A354078167` |
| `ReZygisk-v1.0.0-release.zip` | ReZygisk v1.0.0 module, unmodified | `7904649B8DCAF2B060C3432DF4FEE302AEB1258DA199D2B425335E82D49510E6` |

The installer checks the first two before using them. Licenses and source links are in
`THIRD_PARTY_NOTICES.md`.

## License
The scripts in this repo are MIT (see `LICENSE`). The bundled third-party files keep their own
licenses (Magisk: GPL-3.0, ReZygisk: AGPL-3.0).
