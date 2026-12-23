# TAC-OS Operator Trainer

This repository holds the online settings for **TAC-OS**, an unofficial in-game mod menu for OPERATOR made by **WindowsExpert**. Up to version 1.2.5 it was called Operator Trainer.

**Download the mod on Nexus Mods only.** This repository doesn't contain the mod itself.

## What these files are for

Version 1.1.5 and newer read these small text files when the game starts and every few minutes:

| File | What it does |
|---|---|
| `min-version` | The oldest version that still works. Older versions ask you to update. |
| `allowed-hashes` | Fingerprints of the official builds. Edited or re-uploaded copies don't work. |
| `update-reason` | Shown in the menu when an update is required. |
| `announcement` | A message that pops up when you load into your first map after starting the game. |
| `whats-new` | The "What's new" section of the menu's News page. |
| `known-issues` | The "Known issues" section of the News page. |
| `config` | Settings such as update notices and options that are temporarily unavailable. |
| `signatures` | Proves that the files above are really from me. 2.0.0 and newer stay locked without it. |

## Privacy

The mod only **downloads** the files in this repository.

Version 2.0.0 and newer can also send me data: performance stats (on by default, you can turn them off in **Settings > Help & Bugs > Send Performance Stats**), and bug reports, votes and ratings when you press the button. Your Steam name and Steam ID are not added to them. The [Privacy Policy](PRIVACY.md) says exactly what is sent and how long it is kept.

Version 1.2.5 and older don't send anything.

## Terms of use

TAC-OS is made by WindowsExpert. All rights reserved. For 2.0.0 and newer, the full [Terms of Use](TERMS.md) apply. The most important points:

- Don't modify the mod, decompile it to change it, or remove or bypass its safety checks.
- Don't re-upload or redistribute it, original or modified.
- Official downloads are only available on Nexus Mods.

## Problems

Please report bugs in the **Bugs** tab of the mod's Nexus Mods page, with your log file (`MelonLoader\Latest.log` or `BepInEx\LogOutput.log`) and which mod loader you use.
