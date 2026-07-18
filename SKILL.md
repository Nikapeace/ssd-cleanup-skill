---
name: ssd-cleanup
description: Free up space on a full Windows system drive (C:) by analyzing usage with WizTree, deleting safe caches, running Disk Cleanup, and guiding the user through admin-only steps. Trigger when the user says "make space on C:", "my SSD is full", "free up disk space", "clean my drive", "low disk space", or asks to move heavy files off the system drive.
---

# SSD Cleanup (Windows)

Frees space on a full C: drive safely. Never touches OS-owned folders. Prefers deleting regenerable caches over moving files.

## Step 0 — Access

Request computer-use access to: `File Explorer`, `WizTree`, `Disk Cleanup`.
(PowerShell is click-only — never rely on typing into terminals; give the user commands to run instead.)

## Step 1 — Analyze with WizTree

Ask the user to open WizTree and scan C: (or open it yourself if granted). Read the tree view + treemap. Classify what you see:

| Category | Examples | Action |
|---|---|---|
| OS-owned, never touch | Windows\Installer, WinSxS, WindowsApps, System32, DriverStore, $WinREAgent | Leave alone |
| System files, user-only | pagefile.sys, hiberfil.sys, swapfile.sys | Guide user (Step 4) |
| Safe-to-delete caches | AppData\Local\npm-cache, pip cache, nuget, Temp folders, browser caches | Delete (Step 2) |
| Personal files | Downloads, Documents, Videos, Desktop | Move only if large AND user confirms |
| Installed apps | Program Files, Program Files (x86) | Never move; suggest uninstall of unused apps |

Note: "Files in C:\" at root is usually pagefile + hiberfil (hidden system files) — not movable.

## Step 2 — Delete safe caches

- Navigate File Explorer via Ctrl+L + typed path (e.g. `C:\Users\<user>\AppData\Local\npm-cache`).
- Select contents (Ctrl+A) and press Delete → goes to Recycle Bin (reversible).
- Ask the user to confirm before deleting, and ask THEM to empty the Recycle Bin (permanent deletion is user-only).
- Large caches (100k+ files) take 10–30 min to delete; poll with periodic screenshots, don't block.

## Step 3 — Disk Cleanup

- Open the Disk Cleanup app on C:.
- Basic mode works via clicks. **"Clean up system files" spawns an ELEVATED window — your clicks will silently fail (Windows UIPI).** Detect this: if checkbox clicks don't toggle, it's elevated.
- When elevated, hand off to the user: tell them exactly which boxes to tick (Windows Update Cleanup, error reports, Defender, Temporary files, Delivery Optimization) and to click OK. Do NOT tick Recycle Bin yourself.

## Step 4 — User-only actions (give exact instructions, never do these yourself)

- Hibernation file (usually 3–8 GB): `powercfg /h off` in an admin terminal.
- Pagefile resize/relocate: Settings → System → About → Advanced system settings → Performance → Advanced → Virtual memory.
- Emptying Recycle Bin.
- Uninstalling unused apps.

## Step 5 — Verify

Check This PC (or rescan WizTree) and report before/after free space.

## Gotchas learned in the field

- Check what drive letters actually are: a "D:" may be a cloud mount (OneDrive via AirLiveDrive etc.) — warn the user before "moving" files there, it's an upload.
- Popup windows from non-granted apps block all input; ask the user to close them or request access.
- File Explorer address bar: use Ctrl+L, and verify navigation took effect with a screenshot before acting.
- Progress dialogs vastly undercount at first ("discovering items") — wait for the real total.
