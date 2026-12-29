# Keys to the Keys (beta)

Jason's house in Key Lento, back as a home after the story: repaired, furnished and lived in, for Jason and Lucia.

> **BACK UP YOUR OWN SAVES BEFORE YOU INSTALL THIS MOD.** It changes your save for good, and your backup is the only way back. [How to do it](#before-you-install)
>
> This is a beta, so expect bugs. Please [report what you find](#found-a-bug).

## What it changes

**The house**
- The burned-down house is whole again, inside and out, with your own bedroom wall colour from the story
- Bed, couch, TV, shower and wardrobe work for both characters
- The cash stash is back, shared by Jason and Lucia

**Living there**
- Keys is your home instead of the penthouse. A save made there starts there
- Your partner lives with you: they move around the house, go out in the daytime, come home in the evening and go to bed at night
- Switching and hanging out work from home

**Outside**
- Jason's car stands on the driveway and Lucia's under the house. After every load, both are back home
- One save spot for another car, under the house
- The punching bag hangs under the house, next to the car spot. Walk up to it unarmed and punch; there is no prompt
- Jason's boats and bikes are back at the house

**House rules, as at the game's other homes**
- No weapons in the house, unless you are wanted
- You walk indoors and on the porches

**Also different**
- The final mission's marker is hidden on the map. The mission itself stays in the Story list

The mod does nothing until you have finished the story.

## Not in yet
- A settings menu. Everything is on or off together
- Only one save spot for an extra car
- Hugs and kisses with your partner at Keys, as in the later homes
- Lucia's own way into the shared bed; for now she climbs over Jason

## Known bugs
- **The final mission has not been tested with the mod yet.** Keep a save without the mod if you want to play it again
- Lucia cannot use her phone while she is in bed with Jason
- Only part of Lucia's bedwear may show
- Jason does not walk into the bathroom by himself. He is moved in and out of it while you are not looking. If you keep watching him, he goes to bed in his clothes
- The bed covers can disappear for about two seconds after Lucia gets out of bed
- Burned rubble can lie on the floor after you load a save made at Keys. Some days it is there after many loads, other days never. Loading again may clear it; as far as we know only the look is affected
- A car spot can show up at Jason's mailbox
- The picture can be blurry for a few seconds after loading a save made at Keys
- Lucia looks grey in the character switcher

## Planned
- A settings menu: mod on and off, house repaired or not, bedroom wall colour, and help with preparing a save before you remove the mod
- Hugs, kisses and other close moments at home
- Lucia using her own side of the bed
- A second save spot
- Workouts at the house
- A full test with VODKA 0.9.2

## Before you install
- **Finish the story first.**
- You need the PC version in single player, with VODKA 0.7.7 or newer. Most testing was on VODKA 0.9.1. VODKA 0.9.2 is not tested yet.
- **LarpMoreBetter: not tested by us.** A player tested version 0.9.3 of this mod with LarpMoreBetter 0.9.1 independently: the house works, but "Head out" at Keys crashes the game ([issue 14](https://github.com/fb6cujo/keys-to-the-keys/issues/14)). We are working on it. Until then, please do not use "Head out" at Keys there.
- You also need a mod loader: **ViceHook 0.31.0 or VISE 1.2.0. Never put both in the same folder**, or the game crashes at the start. VISE works since version 0.9.2 of this mod.
- **Back up your own saves first.** Close the game and copy the whole save folder to a safe place. It is usually `%LOCALAPPDATA%\larp\data\<some code>\saves`.
- **The mod changes your save for good.** Keys becomes a property you own, and the game stores that the next time it saves, autosave included. Removing the mod does not undo it; only your backup does.
- Pick up Jason's $5,000 Rainy Day Fund in the burned house first, if you have not yet. It is not tested whether you can still reach it with the mod on.

## Install
1. Close the game. **Back up your saves now if you have not yet.**
2. Download `KeysToTheKeys.asi` from [Releases](https://github.com/fb6cujo/keys-to-the-keys/releases) and put it in VODKA's `mods` folder. That is the right folder with VISE too.
3. Start the game and load your save.

**You were a playtester?** Delete `Keys2Keys-Playtest.asi` first. Never keep both.

To check the download, compare this with the SHA-256 on the release page:

```powershell
Get-FileHash KeysToTheKeys.asi
```

## Antivirus warnings
Some antivirus programs flag this mod. On 28 December 2026, 1 of 70 scanners on VirusTotal flagged version 0.9.3: [see the full result](https://www.virustotal.com/gui/file/475d071f763c8d392bb5067a029edd979cbf74f3eee3d1f09e4e1a5c6c3543a6).

We checked the file and believe this is a false alarm. The scanners do not say exactly why they flag it, but these things can look suspicious:
- It is new and has no digital signature
- It changes the running game's memory. That is how the mod works
- It checks a few keys while you play, for walking and for the character switcher. It does not record what you type
- It goes online once per start, to ask GitHub if there is a newer version. It downloads and installs nothing, and [you can turn this off](#updates)

**Not sure? Then wait.** Please do not turn off your antivirus for this mod.

Only download it from this page, and [compare the SHA-256](#install) to be sure you have the same file. We will never ask you to run a command from a comment.

## Updates
When the game starts, the mod asks GitHub once if there is a newer version, and tells you in the game if there is (bottom left, after your first few steps). It downloads and installs nothing by itself, and sends nothing about you or your save. As with any website, GitHub sees your internet address.

To turn this off, put an empty file named `KeysToTheKeys-noupdate.txt` in the `mods` folder.

## Good to know
- **You start where you saved.** Only saves made at Keys start at Keys. Right next to the house (about 50 m) counts as Keys too.
- **Your partner's times are not exact.** They are usually home around 6:30 PM.
- **You can only carry $20,000.** That is the game's own limit: anything above it is lost, also when you take it out of the stash.

## Remove
1. With the mod still on, **empty the stash**. You cannot reach it without the mod. If there is more than $20,000 in it, take it out in parts and bank it in between.
2. Drive any extra car out of the spot under the house. If you leave it there, it stays in your save, but it does not stand at the house without the mod.
3. Save in a new slot and close the game.
4. Delete `KeysToTheKeys.asi`.

Your save still loads. The house is a ruin again, the penthouse is home again, and Keys stays on the map as a property you own.

## Found a bug?
**By yourself:** open an [issue](https://github.com/fb6cujo/keys-to-the-keys/issues/new/choose) and fill in the form.

**With an AI assistant (Claude or another one):** give it [`FOR-YOUR-AI.md`](FOR-YOUR-AI.md) and your log. It can help you write the report, and post it for you once you have seen it.

Either way, please add `KeysToTheKeys.log` from the `mods` folder, and the time on your PC's clock when it happened. After a crash, start the game once more and add `KeysToTheKeys-report.txt` too.

Windows user names are taken out of both files, but have a look before you post them: **everything here is public.**

## Licence
Free to use. Please do not re-upload the file or use parts of it elsewhere. See [`LICENSE.txt`](LICENSE.txt). Notices for ViceHook and VISE are in [`THIRD-PARTY.md`](THIRD-PARTY.md).

Unofficial fan project, not connected to Rockstar Games or Take-Two Interactive.
