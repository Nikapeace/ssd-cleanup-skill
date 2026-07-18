# ssd-cleanup

A Claude skill that frees up space on a full Windows system drive (C:) safely.

## What it does

- Analyzes disk usage with WizTree and classifies folders (OS-owned vs caches vs personal files)
- Deletes regenerable caches (npm, pip, temp) via File Explorer, reversibly through the Recycle Bin
- Drives Windows Disk Cleanup, handing off elevated steps to the user
- Guides the user through admin-only actions (hibernation file, pagefile, emptying the bin)
- Verifies freed space before/after

## Install

Download `ssd-cleanup.skill` (or zip the `SKILL.md` folder) and add it to Claude via Settings > Capabilities, or click "Save skill" when Claude presents the file in a Cowork session.

## Safety notes

The skill never touches Windows system folders, never permanently deletes files itself, and asks for confirmation before any deletion.
