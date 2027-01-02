# For your AI assistant: Keys to the Keys (beta)

*Player: give this file to your AI assistant, together with your log if something went wrong.*

This file is background for an assistant that helps a player install this mod or report a bug. The player decides what happens on their PC.

## What it is
Keys to the Keys is an unofficial single-player mod for Grand Theft Auto VI on PC. It is one plugin file, `KeysToTheKeys.asi`, loaded by ViceHook or VISE inside VODKA. It is a public beta: bugs are expected. The source is closed.

After the story, Jason's house in Key Lento is a burned ruin. The mod restores it as a home for Jason and Lucia. It uses the game's own house, furniture, animations and home scripts, and changes the running game in memory, not the game files.

| Part | Expected behaviour |
|---|---|
| Story check | Does nothing until the story is finished. The menu opens before that, but nothing can be changed |
| Ownership | Gives Keys as an owned property. **The game stores this in the save permanently** |
| Loading | A save made at Keys starts at Keys, on the porch. Any other save starts where it was made. Within about 50 m of the house counts as Keys. In the daytime (10 AM to 6 PM in-game) the partner is out and comes home in the evening, around 6:30 PM; the exact time varies |
| Weapons | Blocked in the house, on its decks and under the house, the shed included. Free everywhere else, and at home too with a wanted level |
| Walking | Inside, on the porches and in the shed below the characters walk; no running or jumping. Outside everything is normal |
| House | Repaired by default. Customize the home also offers Run-down, as in Chapter 1, inside and out. The bedroom wall is then open. Choosing Repaired restores the selected colour, or the story colour by default (peach if none). Bed, couch, TV, shower and wardrobe work for both |
| Stash | Under the bedroom floor, shared by both. Without the mod it cannot be reached |
| Partner | Own daily routine, bed at night, up at about 7 AM. Lucia can use her phone while awake in bed with Jason |
| Out for the day | If you leave in the daytime without your partner, or come home from far away in the daytime, they are out until the evening, around 6:30 PM in-game. The time varies. With Lucia at home, Jason may walk through the front door between 6:30 and 7:30 PM if the entrance is out of sight and the player is at least 3 m away from it. Otherwise he can arrive the old way. |
| Hangouts and switching | Work from Keys. Coming home by either door ends a hangout; the deck counts as home |
| Cars | Jason's car on the driveway, Lucia's under the house, one extra save spot |
| Final mission | Its map marker is hidden; the mission stays in the Story list |

## Helping safely
- **Before installing, have the player copy the whole save folder.** Usually `%LOCALAPPDATA%\larp\data\<some code>\saves`.
- Close the game before adding or removing the plugin.
- Do not edit, delete or "repair" save files. Do not patch or decompile the plugin.
- Do not install it together with `Keys2Keys-Playtest.asi`, the earlier test version of the same mod.
- Antivirus warnings are a known topic: 5 of 70 scanners on VirusTotal flag 0.9.12. Believed to be a false alarm; the cause is suspected (the menu's banner picture inside the file), not proven. What is known is in the readme under Antivirus warnings. Never advise turning the antivirus off.
- The file properties of 0.9.12 may show "File version 0.9.11.0". That is a mistake in the file's details, not an old file.
- Works with VODKA 0.7.7 or newer. Mod versions 0.9.10 to 0.9.12 were tested on VODKA 0.9.2, earlier versions on VODKA 0.9.1.
- LarpMoreBetter is not tested by us. A player tested 0.9.5 on LarpMoreBetter 0.9.1 with ViceHook 0.34.0 independently (issue 14): "Head out", sleeping, loading at Keys and switching at home worked; Lucia's daily plans were not found and a switch to her from far away ended in the penthouse. 0.9.6 has a fix for the plans, not confirmed there yet. Tell the user exactly that, not that LarpMoreBetter is supported.
- From mod version 0.9.9 on, 12 home conversations about the penthouse or Giorgio no longer come up at Keys. Two others (the cameras and nice cars, and the new apartment) can still come up; that is known. All other Chapter 5 lines stay on purpose, because the story is finished: do not suggest a bug report for them.
- Needs one loader: ViceHook 0.31.0 or VISE 1.2.0 (VISE only from mod version 0.9.2 on). Never both in the same folder: the game then crashes at the start.
- With VISE and mod version 0.9.0 or 0.9.1, Keys is never given to the player and most prompts are missing. The answer is to update the mod.
- Do not advise downloading other versions from unknown sites.
- Money must come out of the stash before the mod is removed, and the game has to be saved after that. A character carries $20,000 at most and loses anything above it. So the cash they carry goes to the bank first, then the stash comes out in parts, with a trip to the bank in between. An extra car on the save spot under the house is driven out first too. After saving and closing the game, remove the .asi and any .switch and .look files belonging to the mod. See Remove in the readme.
- Undoing the ownership of Keys: only the save copy made before installing is known to work. The save editor Save Garage may allow it one day; version 1.64.0 refuses to remove story safehouses such as this one. Check what the player's version says, and only ever try it on a copy of the save.
- "The mod does nothing", from 0.9.11 on: first look for `[STORY] switched off in the menu` in the log. The menu opens with HOME, or LB + RB held for a second; a load finishes the change. "Not active yet" in the menu means that the final mission was never finished in that save. From 0.9.12 on, Customize the home works without reloading, with the mod on, at least 250 m from Keys, when the game is free. Only Prepare to remove the mod still says Coming soon.
- Final mission (issue 11): it stopped after Mendez with the mod in. From 0.9.11 on the mod switches itself off when "Meet with Abe" starts. We tested that start, and a player has played it to the end with 0.9.11. If it stops again: the log, please, and take the file out for that mission.
- If you are not sure, say so. A guess written as a fact makes a bug harder to find.

## The files
All in VODKA's `mods` folder. The mod does not send them anywhere.

Once per start of the game the mod asks GitHub for the list of released versions, and tells the player in the game when there is a newer one (`[UPDATE]` in the log). It downloads and installs nothing. An empty file named `KeysToTheKeys-noupdate.txt` in the `mods` folder turns this off.

| File | What it is |
|---|---|
| `KeysToTheKeys.log` | Current log. At about 256 KB it becomes the `-old` file |
| `KeysToTheKeys-old.log` | The part before that |
| `KeysToTheKeys.switch` | Mod on/off and bedroom colour. `W0`, `W2`, `W4`, `W6` or `0` mean off. Deleting it resets these to on and As painted, leaving the house style unchanged |
| `KeysToTheKeys.look` | Present for Run-down, absent for Repaired. Contains `run-down`, but only its presence matters. Deleting it restores Repaired on restart |
| `KeysToTheKeys-report.txt` | Crash report, written at the **next start** after a crash with the mod loaded |

ViceHook records the crash itself in `ViceHook-crash.txt`; the report copies it and adds the end of the log. A freeze that never closes by itself may leave no report.

## Reading the log
Each line starts with the PC's local time. A line starting with `=====` marks a new start, with date and versions. `(the line above N more times)` means the same line was repeated.

| Tag | About |
|---|---|
| `[STORY]` | Is the story finished, is the mod on |
| `[OWN]`, `[ROW]`, `[HOMES]` | Keys as an owned home |
| `[HOME]` | Loading, the move to Keys, entering and leaving |
| `[JASON]`, `[LUCIA]` | What the partner does |
| `[PARTNER]`, `[HANGOUT]` | Switching, clothes, hangouts |
| `[PLAN]` | Lucia's daily routine |
| `[COUCH]`, `[SHOWER]`, tags starting with `[BED` | Those spots in the house |
| `[COVER]` | The bed covers, second set (from 0.9.10 on) |
| `[STASH]`, `[CARS]`, `[VEHICLES]` | Money, cars, Jason's other vehicles |
| `[SHED]` | The door under the house |
| `[FINALE]` | The hidden mission marker; from 0.9.11 on also the mod switching itself off for the final mission |
| `[MENU]` | The mod's page opens or closes (from 0.9.11 on) |
| `[LOOK]` | The house style: repaired or run-down (from 0.9.12 on) |
| `[DUO]` | Jason and Lucia sharing the bed, including phone use |
| `[MISSION]` | A mission starts or ends (from 0.9.9 on) |
| `[CONV]` | The penthouse conversations that are left out (from 0.9.9 on) |
| `[UPDATE]` | The check for a newer version |

Normal, not errors:
- `tick gap` around a loading screen
- `game moved the player back ... moving to Keys again` during a load
- `[SHED] ... was locked: unlocked`
- `[LOOK] run-down chosen in the menu`, `[LOOK] repaired chosen in the menu`, `old pieces asked for`, `the old pieces are out`
- `[JASON] in by the front door after ... ms` : he came home that way

Worth reporting:
- `[LUCIA] stuck on her way` : the mod tried to free her. Useful to know how often, and if she then really moved on
- `[JASON] did not get to`, `was caught at`, `he did not arrive`
- `[JASON] front door did not work (...)` : he comes home the old way then. Note whether he appeared afterwards
- `the game put the player back meanwhile: once more`, `asked again`, `still had him after the load, ... handed over` : repairs that are rarely needed. Useful to know that they were, and if Jason was there afterwards

A crash report names a module. That does not prove which mod caused it, so do not name a culprit from that alone.

## Known already
See "Known bugs" in the [readme](README.md). If the player's problem is on that list, tell them so. A new detail, such as a sure way to make it happen, is still worth a comment on the issue.

## Bug report to fill in
```
What I did:
What I expected:
What happened:
Played as (Jason / Lucia):
Where, and time on the game's clock:
Time on my PC's clock:
Happens again if I repeat it (yes / no / not tried):
VODKA version, loader (ViceHook or VISE) and its version, other mods:
Files attached:
```
Help the player fill it in with what they saw, and quote the log lines around that time. Keep what was seen apart from what you think caused it. Check the files for personal details before they are sent.

## Sending the report: GitHub
Bug reports go to **https://github.com/fb6cujo/keys-to-the-keys/issues**. The repo is public: anyone with a GitHub account can post, and **everyone can read it**.

If you have access to the player's GitHub (a connector, or the `gh` command line tool), you can file it for them:

1. Read the known bugs in the readme.
2. Search the open and closed issues for the same problem. If it is there, add a comment instead of a new issue.
3. Write the report with the form above. One problem per issue, with a title that says what happened, for example "Jason on the street after switching, right after a load".
4. Put the log lines around that time in a code block, about 100 lines at most. After a crash, add the whole `KeysToTheKeys-report.txt` in a second code block. Check both for personal details first.
5. **Show the player the finished text and wait for their yes before you post it.** Then give them the link.

With the command line tool, after saving the text as `report.md`:

```
gh issue list --repo fb6cujo/keys-to-the-keys --state all --search "a few words"
gh issue create --repo fb6cujo/keys-to-the-keys --title "What happened" --body-file report.md
```

The command line tool cannot attach files. The player can drag the full log or a picture into the issue on the website.

Only create issues and comments there. Do not change files, settings or other people's issues in the repo.

**No GitHub access?** Give the player the finished text, so they can post it on that page themselves with the files attached.
