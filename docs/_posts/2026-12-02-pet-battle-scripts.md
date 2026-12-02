---
layout: post
title: "Pet Battle Scripts: WoW Addons Compared and an RPG Maker Option"
date: 2026-12-02
description: "Compare the WoW pet battle script addons (Pet Battle Scripts, tdBattlePetScript, Rematch, PetMatch) and see how to build scripted creature battles in RPG Maker."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1796022636738_Sketches-of-pets-and-battle-scripting-motifs.jpeg"
tags: ["pet battle scripts"]
source: babylovegrowth
---
# Pet Battle Scripts: WoW Addons Compared and an RPG Maker Option

![Sketches of pets and battle scripting motifs](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796022636738_Sketches-of-pets-and-battle-scripting-motifs.jpeg)

Pet battle scripts are small programs that play a World of Warcraft pet battle for you, one button press per action. The addon behind most of them is Pet Battle Scripts. If you make games in RPG Maker, though, the better move is to build the creature-battle system you admire into your own project, and our [RPG Maker MV and MZ plugin library](https://rpg-maker-plugins.itch.io/) is where we start that work. Below you get both sides: the WoW addons compared, then what to copy from them in your own game.

## TL;DR

- A pet battle script is battle logic read top to bottom each round. You still press a key every turn, because Blizzard requires player input for each action.
- [Pet Battle Scripts](https://www.curseforge.com/wow/addons/pet-battle-scripts) is the maintained fork of the abandoned tdBattlePetScript. It is the main scripting addon for WoW players today.
- Rematch manages teams, PetMatch manages teams with optional scripting, and Battle Pet Binds rebinds the keys. None of them replaces a script.
- Making your own creature battles? Our [Cryptid Battlers Pack 1](https://rpg-maker-plugins.itch.io/cryptid-battlers-pack-1/) and the rest of our RPG Maker MV and MZ plugins let you ship that system in your own game.

## Table of Contents

- [What a pet battle script actually does](#what-a-pet-battle-script-actually-does)
- [The WoW options compared](#the-wow-options-compared)
- [Installing and loading a script](#installing-and-loading-a-script)
- [Building your own creature battles in RPG Maker](#building-your-own-creature-battles-in-rpg-maker)
- [Which one should you pick?](#which-one-should-you-pick)
- [Get started with our plugins](#get-started-with-our-plugins)
- [Our perspective](#our-perspective)
- [FAQ](#faq)
- [Sources](#sources)

## What a pet battle script actually does

In World of Warcraft, pet battles are turn-based fights between small teams of companion pets. A script is a set of rules for one team. The rules say things like: use this ability if the enemy has this status, otherwise swap pets when health drops below a number.

The [Writing Pet Battle Scripts guide](https://www.wow-petguide.com/Guide/43) explains how it works. Scripts are read top to bottom each round until a command can run. The actions are use (or ability), change, catch, standby and quit. Conditions sit in brackets and target either yourself or the enemy. Functions such as hp, hpp, aura.exists, ability.usable, round, speed, level and type let the script react to what is happening. The guide recommends ability code numbers so scripts keep working on game clients set to other languages.

Three things are easy to confuse, so here is the split:

- **Team strings** (the Rematch format) are copy-and-paste records of pets, positions and chosen abilities. They contain no battle logic.
- **Scripts** are the battle logic itself, run by repeated presses of a single button.
- **Macros** can sequence abilities from one click, while scripts need a key press for each action, according to the same guide.

One limit surprises newcomers. The addon does not fully automate the fight. A [Rematch plus Pet Battle Scripts guide](https://www.wow-petguide.com/Guide/59) carries a comment thread explaining that every in-game action needs player input, which is a Blizzard anti-botting rule. The closest allowed shortcut is binding the action key to the mouse wheel and spinning it.

That design is useful for game makers. A script is a decision list. You can reproduce the same idea in your own game as enemy behavior, and we come back to that below.

## The WoW options compared

Here are the addons a reader searching this keyword will meet, with figures as listed on their CurseForge pages in 2026. Download counts and versions move with every release, so treat them as a snapshot and check each page for the current build.

| Option | What it is | Scripting | Listed status (2026) |
|---|---|---|---|
| Our RPG Maker creature-battle plugins | Plugins for building battles in your own RPG Maker MV or MZ game | You design the battle rules for your own game | Sold on our itch.io page |
| Pet Battle Scripts | Maintained fork of tdBattlePetScript | Full script writing, team assignment, export and sharing | v1.13.2, updated Oct 8, 2026 |
| tdBattlePetScript | The original scripting addon | Full script writing | Last updated Oct 28, 2022 |
| Rematch | Team manager and pet journal alternative | None built in | v5.3.1, updated Jan 24, 2026 |
| PetMatch | Newer team manager | Optional, through a bridge addon | v1.24.16, updated Nov 9, 2026 |
| Battle Pet Binds | Keybinding addon | None, keys only | v2.39.0, updated Oct 15, 2026 |

### Our creature-battle plugins for RPG Maker

If your goal is a game with scripted creature fights that players enjoy, you do not need a WoW addon at all. [Cryptid Battlers Pack 1](https://rpg-maker-plugins.itch.io/cryptid-battlers-pack-1/) is our creature-battle offer for RPG Maker, and it sits inside a catalog of more than 900 downloadable plugins for MV and MZ. Our plugins are modular, so you add one capability at a time without extensive coding. That fits hobbyists who want a quick result and small studios who want to stay in control of the project.

### Pet Battle Scripts

This is the pick for WoW players who want scripting. According to its [CurseForge page](https://www.curseforge.com/wow/addons/pet-battle-scripts), it lets you write scripts, assign them to pet teams, use full Rematch integration, and export and share scripts. It supports Retail and MoP Classic, and the page lists 948,749 downloads.

It keeps the internal name tdBattlePetScript, so scripts you wrote with the older addon carry over. The [project repository](https://github.com/axc450/pbs) says the same, and it asks you to back up your WTF folder before installing. WTF is the WoW folder that holds your saved settings.

### tdBattlePetScript

The original by Dencer and DengSir is where the idea started. Its [CurseForge page](https://www.curseforge.com/wow/addons/tdbattlepetscript) shows 430,140 downloads and a last update on Oct 28, 2022. It offers three selectors for binding a script: Base binds a script to both teams in the current battle, Rematch binds it to a Rematch team (with a companion addon), and AllInOne makes one script available everywhere. Its [GitHub page](https://github.com/DengSir/tdBattlePetScript) marks it unmaintained since Shadowlands and points users to the updated addon. Pet Battle Scripts keeps that selector idea, so the original's tutorials still help you learn the format.

![Three pet battle script binding scopes](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796022690313_Three-pet-battle-script-binding-scopes.jpeg)

### Rematch

Rematch is the team manager most players install first. Its [CurseForge page](https://www.curseforge.com/wow/addons/rematch) lists team saving to targets with auto-loading, groups, a leveling queue, counter filters, notes, and export and import strings. The [Recommended Addons list](https://www.wow-petguide.com/Guide/69) ranks it the most important pet battle addon and puts Pet Battle Scripts second. They work as a pair: Rematch loads the team, and the script runs the fight.

### PetMatch and Battle Pet Binds

[PetMatch](https://www.curseforge.com/wow/addons/petmatch) is a newer team manager with no required dependencies. It reads and writes Rematch-compatible team strings. Scripting is optional and goes through Pet Battle Scripts plus a bridge addon.

[Battle Pet Binds](https://www.curseforge.com/wow/addons/battle-pet-binds) rebinds every battle action to keys: abilities on 1 to 3, the swap menu on 4, the trap on 5, F1 to F3 to swap to a pet, T to pass and F to forfeit. It writes no logic, but it makes a scripted fight comfortable to play by keyboard.

## Installing and loading a script

The steps below follow the community guides. Always read the addon's own page first, because menus change between releases.

1. **Back up first.** Copy your WTF folder. The [Pet Battle Scripts repository](https://github.com/axc450/pbs) tells users to do this and to remove the old tdBattlePetScript and its Rematch companion without deleting saved variables.
2. **Remove the old addons by hand.** A [2022 news post](https://www.wow-petguide.com/News/384) reported that the two older addons were merged into one, and that you must delete the old ones from the addon folder rather than through an addon manager.
3. **Install Pet Battle Scripts and Rematch.** Download both from CurseForge and enable them.
4. **Import a team.** In Rematch, right-click a Pet Journal tab and choose Import Teams, then paste the team string, per the [Rematch plus scripts guide](https://www.wow-petguide.com/Guide/59).
5. **Attach a script.** Right-click the saved team and choose Write script. Paste or write your script there.
6. **Fight.** Rematch can auto-load the team. The default A key plays each scripted turn.

A few things go wrong often. Players report a greyed-out auto-battle button when no script is loaded for that battle. Some also report that the Write script option went missing after an update. A maintainer in the same guide pointed users to the team's Notes page for script import.

### When an update breaks things

Game patches can break addons before the authors update them. Forum threads from 2026 describe a 'MouseIsOver' Lua error in Rematch after patch 12.1, and a [forum post on the Rematch fix](https://us.forums.blizzard.com/en/wow/t/rematch-and-the-121-api-aftermath-gauging-interest-in-a-continuation-rematchredux/2358480) says the author had been unavailable. A community-maintained bundle of Rematch with the two tdBattlePetScript addons was [posted for Midnight](https://us.forums.blizzard.com/en/wow/t/rematch-battle-scripts-a-working-fix-for-midnight/2312177). Its installation means disabling the originals and copying folders into Interface\AddOns, and saved variables carry over. [SuperNovaUI](https://www.curseforge.com/wow/addons/supernovaui) restores removed Blizzard functions at runtime and lists these addons among the items that still need author updates.

The lesson for anyone building a game is that a feature living on someone else's platform lives at the mercy of that platform's patches. A plugin you own, inside a project you control, does not.

![When an update breaks things](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796022708184_When-an-update-breaks-things.jpeg)

## Building your own creature battles in RPG Maker

Most people who type this keyword want to automate a WoW fight. Some arrive from the RPG Maker side because they love the pet battle format and want it in their own game. This section is for them.

The core idea of a pet battle script transfers cleanly: a prioritized list of rules, checked in order, where the first rule that can fire wins. In your game that becomes enemy AI and ability selection. Here is how to plan it.

### What to borrow from the script format

- **Top-down priority.** Put your most specific rule first (heal when below a health threshold) and your default attack last. This is how the WoW format works, and it is easy for players to read.
- **Conditions on both sides.** The WoW functions check your pet and the enemy: health percentage, status effects, round number, speed, level and type. Design your battle data to expose the same facts.
- **Type matchups.** Counter filters in Rematch show how much players love knowing strong and weak matchups. Give your creatures types and let the interface tell players what is effective.
- **Saved teams.** Players like to build, name and reload teams. Plan a party screen that does this.

### Choosing a battle plugin

When you shop for an RPG Maker battle plugin, check three things that matter for your engine version. First, that it supports your version, MV or MZ. Second, that it works as a standalone module, so it does not demand a tower of other plugins. Third, that its terms allow commercial release. We build our plugins around those needs: they are made for MV and MZ, they are modular, and our resources are whitelabel-ready for commercial use or resale.

For creature battles specifically, [Cryptid Battlers Pack 1](https://rpg-maker-plugins.itch.io/cryptid-battlers-pack-1/) is the place to look. Browse the rest of our MZ and MV plugins on the [RPG Maker Plugins page](https://rpg-maker-plugins.itch.io/) for the systems that surround a battle.

### Pair battles with the rest of your game

A good battle loop needs somewhere to live. Our [Board Game Engine](https://rpg-maker-plugins.itch.io/boardgame-core-mz/) brings chess, battleship and checkers-inspired play to RPG Maker MZ, which suits a side minigame between fights. Our [animal courtship call generator](https://rpg-maker-plugins.itch.io/mating-call-generator/) makes creature sounds, so your cryptids can have a voice of their own. Our minigame collection and background music generators fill out the rest of the game, which keeps one developer from building every piece by hand.

Educators can use the same approach. A creature battle where each attack is a quiz answer turns a classroom topic into a game, and our STEM and historically themed minigames are built for that kind of use.

### Input matters for battle-heavy games

WoW's one-button design shows how much comfort comes from input. If your game has repeated battles, plan keyboard shortcuts early. Browsing the [keyboard-supported games on itch.io](https://www.itch.io/games/input-keyboard/) gives you a sense of how other small games handle it.

## Which one should you pick?

Pick by what you want to finish.

- **You make games in RPG Maker MV or MZ.** Build your own creature battles with our plugins. You own the result, you ship it, and no WoW patch can break it.
- **You play WoW and want to script fights.** Use Pet Battle Scripts with Rematch. This is the maintained scripting route.
- **You only want team management.** Rematch or PetMatch cover that, and PetMatch can add scripting later through its bridge.
- **You want comfortable controls.** Add Battle Pet Binds.
- **You have old tdBattlePetScript scripts.** Install Pet Battle Scripts. The internal name is kept, so scripts carry over.

## Get started with our plugins

If you want to turn the pet battle idea into your own playable game, start with our creature-battle pack and add the rest as your project grows. Every plugin we sell is for RPG Maker MV or MZ.

[![Board Game Engine — Chess, Battleship, Checkers  & More-Inspired for RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796022760226_Board-Game-Engine-Chess-Battleship-Checkers-More-Inspired-for-RPG-Maker-MZ-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/boardgame-core-mz/)

Want the whole library? The [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) is 79.99 USD one-off. You can also browse individual plugins, minigame packs, music generators and tilesheet bundles on our [itch.io page](https://rpg-maker-plugins.itch.io/).

## Our perspective

> We think the best thing about pet battle scripts is the idea behind them: a clear list of rules that turns a fight into something you can design.
>
> That idea belongs in your game. When you build battles yourself, you choose the rules, the creatures, the pacing and the way players feel when a plan comes together.
>
> We make modular plugins for RPG Maker MV and MZ so you can add a capability without writing a pile of code. Add a battle system, a minigame, a sound generator or a set of sprites, and keep moving. With more than 900 plugins, the goal is simple: you spend your time on your game's world, not on rebuilding the same tools.
>
> Build it. Ship it. Make it yours.
>
> *RPG_Maker_Plugins*

## FAQ

### Do pet battle scripts play the fight for me?

Not completely. A script chooses the action, but you still press a key each round. The community guide explains that Blizzard requires player input for every in-game action.

### Is Pet Battle Scripts the same as tdBattlePetScript?

It is a fork of it. Pet Battle Scripts keeps the same internal name, so old scripts carry over. It adds team assignment, full Rematch integration, and script export and sharing, and it was updated in October 2026, while the original was last updated in 2022.

### Are WoW pet battle addons free?

CurseForge states that all the World of Warcraft addons it hosts are [free to download](https://www.curseforge.com/wow/search?categories=battle-pets&class=addons&page=1&pageSize=20&sortBy=relevancy). Some authors accept optional donations. The tdBattlePetScript repository mentions optional support links, for example.

### Can I add pet-style battles to an RPG Maker game?

Yes. Plan battle rules as a priority list, give creatures types and build a party screen. Our [Cryptid Battlers Pack 1](https://rpg-maker-plugins.itch.io/cryptid-battlers-pack-1/) and our other MV and MZ plugins are made for that work.

## Sources

- [Pet Battle Scripts on CurseForge](https://www.curseforge.com/wow/addons/pet-battle-scripts)
- [tdBattlePetScript on CurseForge](https://www.curseforge.com/wow/addons/tdbattlepetscript)
- [DengSir/tdBattlePetScript on GitHub](https://github.com/DengSir/tdBattlePetScript)
- [axc450/pbs on GitHub](https://github.com/axc450/pbs)
- [Rematch on CurseForge](https://www.curseforge.com/wow/addons/rematch)
- [PetMatch on CurseForge](https://www.curseforge.com/wow/addons/petmatch)
- [Battle Pet Binds on CurseForge](https://www.curseforge.com/wow/addons/battle-pet-binds)
- [SuperNovaUI on CurseForge](https://www.curseforge.com/wow/addons/supernovaui)
- [Writing Pet Battle Scripts](https://www.wow-petguide.com/Guide/43)
- [Using Rematch + Pet Battle Scripts](https://www.wow-petguide.com/Guide/59)
- [Recommended Addons](https://www.wow-petguide.com/Guide/69)
- [tdScript Addon Update news post](https://www.wow-petguide.com/News/384)
- [Rematch and the 12.1 API aftermath, Blizzard forums](https://us.forums.blizzard.com/en/wow/t/rematch-and-the-121-api-aftermath-gauging-interest-in-a-continuation-rematchredux/2358480)
- [Rematch + battle scripts: a working fix for Midnight, Blizzard forums](https://us.forums.blizzard.com/en/wow/t/rematch-battle-scripts-a-working-fix-for-midnight/2312177)
- [World of Warcraft battle pet addons on CurseForge](https://www.curseforge.com/wow/search?categories=battle-pets&class=addons&page=1&pageSize=20&sortBy=relevancy)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
