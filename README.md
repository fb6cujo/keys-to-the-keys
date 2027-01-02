# Keys to the Keys (beta)

A single-player mod for Grand Theft Auto VI on PC: Jason's house in Key Lento, back as a home after the story. Repaired or run-down, furnished and lived in, for Jason and Lucia.

> **BACK UP YOUR OWN SAVES BEFORE YOU INSTALL THIS MOD.** It changes your save permanently, and your backup is the only way back. [How to do it](#before-you-install)
>
> This is a beta, so expect bugs. Please [report what you find](#found-a-bug).

## What it changes

**The house**
- The house is repaired by default, inside and out. You can also choose how it looked in Chapter 1
- Bed, couch, TV, shower and wardrobe work for both characters
- The cash stash is back, shared by Jason and Lucia

**Living there**
- Keys is your home instead of the penthouse. A save made there starts there
- Your partner lives with you, goes out during the day and comes home in the evening. Jason can walk in through the front door if it is out of sight and you are not standing right next to it
- Switching and hanging out work from home
- Lucia can use her phone while lying awake in bed with Jason
- At Keys, 12 home conversations about Giorgio's penthouse no longer come up; two rare ones still can. All other Chapter 5 lines stay

**A small menu**
- Press **HOME**, or hold **LB + RB** for a second on a controller
- It also opens before the story is finished, but nothing can be changed until the final mission is done in that save
- Switch the mod on or off
- **Customize the home** lets you choose Repaired or Run-down. Move at least 250 m away from Keys first. Your choice takes effect straight away and stays after a restart
- Choose the bedroom wall colour as painted in your story, peach, green or blue. While the house is run-down, the wall is open. Your colour comes back when you choose Repaired
- After switching the mod on or off, load your save once to finish. Your choice is kept, also after a restart
- The switch and Customize the home are greyed out near Keys, during missions and while the game is busy. The menu tells you why

**Outside**
- Jason's car stands on the driveway and Lucia's under the house. After a load, both are back home, unless you are sitting in a car at that moment or have just parked one there
- One save spot for another car, under the house
- With the house repaired, the punching bag hangs under the house, next to the car spot. Walk up to it unarmed and punch; there is no prompt
- Jason's boats and bikes are back at the house

**House rules, as at the game's other homes**
- No weapons in the house, unless you are wanted
- You walk indoors, on the porches and in the shed below, no running or jumping

**Also different**
- The final mission's marker is hidden on the map. The mission itself stays in the Story list
- While you replay the final mission, the mod switches itself off and the house is a ruin again, as the story expects. It comes back when the mission is over or you load a save. A player has played it to the end this way with 0.9.11 ([#11](https://github.com/fb6cujo/keys-to-the-keys/issues/11))
- When both of them are at Keys, your partner has a dot on the map, as at the game's other homes

The mod changes nothing in the game until you have finished the story. You can open its menu before that, but nothing can be changed there.

## Not in yet
- Only one save spot for an extra car
- Hugs and kisses with your partner at Keys, as in the later homes
- Lucia's own side of the shared bed; for now Jason moves over for her

## Known bugs
- Only part of Lucia's bedwear may show
- On Lucia's first visit home after switching far away, pressing the key at the bed may do nothing. Try again, or switch to Jason and back ([#16](https://github.com/fb6cujo/keys-to-the-keys/issues/16))
- Right after starting the game, the picture can look a little rough for about a second
- Lucia looks grey in the character switcher
- After a night together, it can take part of the morning until Jason has his normal day and "Head out" back

## Planned
- Help with preparing a save before you remove the mod
- Hugs, kisses and other close moments at home
- Lucia using her own side of the bed
- A second save spot
- Workouts at the house
- Two more penthouse conversations that can still come up at Keys

## Before you install
- **Finish the story first.**
- You need the PC version in single player, with VODKA 0.7.7 or newer. Versions 0.9.10 to 0.9.12 of this mod were tested on VODKA 0.9.2, earlier versions on VODKA 0.9.1.
- **LarpMoreBetter: independently tested by a player, not by us.** Version 0.9.5 of this mod ran on LarpMoreBetter 0.9.1 with ViceHook 0.34.0: "Head out", sleeping, loading a save made at Keys and switching at home worked. Two things did not: Lucia's daily plans, and switching to her from far away. Version 0.9.6 has a fix for the plans, but nobody has confirmed it there yet ([issue 14](https://github.com/fb6cujo/keys-to-the-keys/issues/14)). Back up your saves first
- You also need a mod loader: **ViceHook 0.31.0 or VISE 1.2.0. Never put both in the same folder**, or the game crashes at the start. VISE works since version 0.9.2 of this mod.
- Pick up Jason's $5,000 Rainy Day Fund in the burned house and save, if you have not yet. It is not tested whether you can still reach it with the mod on.
- **Then back up your own saves.** Close the game. Paste `%LOCALAPPDATA%\larp\data` into the address bar of the File Explorer and press Enter. Open the folder with the random code there, and copy the whole `saves` folder to a safe place.
- **The mod changes your save permanently.** Keys becomes a property you own, and the game stores that the next time it saves, autosave included. Removing the mod does not undo it; only your backup does.

## Install
1. Close the game. **Back up your saves now if you have not yet.**
2. Download `KeysToTheKeys.asi` from [Releases](https://github.com/fb6cujo/keys-to-the-keys/releases) and put it in VODKA's `mods` folder. That is the right folder with VISE too.
3. Start the game and load your save. The first time you still start where you last saved, for example at the penthouse. Go to Key Lento. The house is repaired unless you chose Run-down. Save there, and you start there whenever you load that save.

**You were a playtester?** Delete `Keys2Keys-Playtest.asi` first. Never keep both.

To check the download, open PowerShell in the folder with the file and compare this with the SHA-256 on the release page:

```powershell
Get-FileHash .\KeysToTheKeys.asi
```

## Antivirus warnings
Some antivirus programs flag this mod. On 2 January 2027, 5 of 70 scanners on VirusTotal flagged version 0.9.12, Microsoft's among them: [see the full result](https://www.virustotal.com/gui/file/85853eeb9c84f7cbece6b6a541e12729d3a0673cca3c5142270efe11920bb0d2).

We believe this is a false alarm. Before this release we had the mod's whole source code checked again, and nothing in it acts like malware. The scanners do not say why they flag a file, so here is what we found out, and what is still a guess.

**Our main suspect is the menu.** In our earlier scans, APEX, Symantec and Trapmine never flagged the mod. They started with 0.9.11, the version that added the menu. Its banner picture is stored inside the mod's file. To a scanner, a compressed picture looks like scrambled data, and malware often hides things that way. This fits, but it is not proven.

**Other things that can look suspicious:**
- It is new and has no digital signature
- It changes the running game's memory. That is how the mod works
- It checks a few keys while you play, for walking, for the character switcher and for its menu. It does not record what you type
- It goes online once per start, to ask GitHub if there is a newer version. It downloads and installs nothing, and [you can turn this off](#updates)

**What sounds worse than it is.** VirusTotal also lists what it thinks the file can do. Three of those notes sound alarming:
- *Mentions analysis tools:* it searches for "frida", the name of a tool for taking programs apart, and finds it in the word "**Frida**y"
- *Memory that can run code:* we checked every place where the mod asks for memory. All of it is for plain data, none of it can run code
- *Logs keystrokes:* this is the check for a few keys from the list above

**Not sure? Then wait.** Please do not turn off your antivirus for this mod. If the file is suddenly gone from the `mods` folder, your antivirus has probably moved it to its quarantine.

Only download it from [Releases](https://github.com/fb6cujo/keys-to-the-keys/releases) here, and [compare the SHA-256](#install) to be sure you have the same file. We will never ask you to run a command from a comment.

## Updates
When the game starts, the mod asks GitHub once if there is a newer version, and tells you in the game if there is (bottom left, after your first few steps). It downloads and installs nothing by itself, and sends nothing about you or your save. As with any website, GitHub sees your internet address.

**To update:** close the game, download the new `KeysToTheKeys.asi` from [Releases](https://github.com/fb6cujo/keys-to-the-keys/releases) and replace the old one in the `mods` folder.

To turn this off, put an empty file named `KeysToTheKeys-noupdate.txt` in the `mods` folder. If Windows hides file endings, make sure it is not called `.txt.txt`.

## Good to know
- **You start where you saved.** Only saves made at Keys start at Keys. Right next to the house (about 50 m) counts as Keys too.
- **Your partner's times are not exact.** They are usually home around 6:30 PM.
- **You can only carry $20,000.** That is the game's own limit: anything above it is lost, also when you take it out of the stash.

## Remove
1. With the mod still on, **empty the stash**. You cannot reach it without the mod. You can only carry $20,000, so bank the cash you have on you first. Then take the money out in parts and bank it in between.
2. Drive any extra car out of the spot under the house. If you leave it there, it stays in your save, but it does not stand at the house without the mod.
3. Save in a new slot and close the game.
4. Delete `KeysToTheKeys.asi`. Also delete `KeysToTheKeys.switch` and `KeysToTheKeys.look` if present. They remember your menu choices.

Your save still loads. The house is a ruin again, the penthouse is home again, and Keys stays on the map as a property you own.

## Found a bug?
**By yourself:** open an [issue](https://github.com/fb6cujo/keys-to-the-keys/issues/new/choose) and fill in the form.

**With an AI assistant (Claude or another one):** give it [`FOR-YOUR-AI.md`](FOR-YOUR-AI.md) and your log. It can help you write the report, and post it for you once you have seen it.

Either way, please add `KeysToTheKeys.log` from the `mods` folder, and the time on your PC's clock when it happened. After a crash, start the game once more and add `KeysToTheKeys-report.txt` too.

Windows user names are taken out of both files, but have a look before you post them: **everything here is public.**

## Licence
Free to use. Please do not re-upload the file or use parts of it elsewhere. See [`LICENSE.txt`](LICENSE.txt). Notices for ViceHook and VISE are in [`THIRD-PARTY.md`](THIRD-PARTY.md).

Unofficial fan project, not connected to Rockstar Games or Take-Two Interactive.
