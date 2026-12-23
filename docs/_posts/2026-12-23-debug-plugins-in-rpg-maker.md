---
layout: post
title: "How to Debug Plugins in RPG Maker MV and MZ"
date: 2026-12-23
description: "Find which RPG Maker MV or MZ plugin is breaking your game: open the F8 console, read the stack trace, clear Plugin Manager warnings and isolate conflicts."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1797876408649_Debugging-tools-sketched-around-a-clear-title-area.jpeg"
tags: ["debug plugins in rpg maker"]
source: babylovegrowth
---
# How to Debug Plugins in RPG Maker MV and MZ

![Debugging tools sketched around a clear title area](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797876408649_Debugging-tools-sketched-around-a-clear-title-area.jpeg)

Most plugin crashes in RPG Maker MV and MZ get fixed the same way: open the developer console with F8, read the error, then switch plugins off until the game runs and bring them back in batches until it breaks again. That routine works on any project. If your project is on MZ, our free [Project Doctor health check](https://rpg-maker-plugins.itch.io/project-doctor/) is a quick first pass before you start switching things off by hand.

This guide walks through the whole process in the order you'll actually use it: telling your own mistake from a real bug, reading the console, clearing warnings in the Plugin Manager, isolating a conflict, and confirming the fix held.

## TL;DR

- Press F8 during a playtest to open the developer tools, and read the Console tab. A screenshot of the in-game error screen tells you very little.
- In MZ, check the warning area at the bottom of the Plugin Manager first. It flags duplicates, MV plugins and wrong load order.
- To find a conflict, turn every plugin off, confirm the error is gone, then re-enable plugins in small batches, saving before each test.
- After adding or changing a plugin, test with a new save file, because old saves may not include the plugin's data.
- Reread the plugin's help text before blaming the plugin. Missing base plugins, typos in parameters and bad notetags cause a large share of errors.

## Table of Contents

- [Sort the problem before you touch anything](#sort-the-problem-before-you-touch-anything)
- [Open the console and read the error](#open-the-console-and-read-the-error)
- [Clear the Plugin Manager warnings first (MZ)](#clear-the-plugin-manager-warnings-first-mz)
- [Isolate a conflict by switching plugins off](#isolate-a-conflict-by-switching-plugins-off)
- [Check save files, versions and the MV/MZ mismatch](#check-save-files-versions-and-the-mvmz-mismatch)
- [Use debug mode to test your game logic](#use-debug-mode-to-test-your-game-logic)
- [Confirm the fix](#confirm-the-fix)
- [Where our plugins and tools fit in](#where-our-plugins-and-tools-fit-in)
- [Our perspective](#our-perspective)
- [FAQ](#faq)
- [Sources](#sources)

## Sort the problem before you touch anything

A plugin error has a handful of possible origins, and knowing which one you're facing saves hours. Broadly, the cause is one of these: you set something up wrong, the engine's own core files are outdated or edited, a single plugin has a bug, or two plugins fight over the same piece of engine code.

The common user-side causes are easy to list. A plugin file was renamed (the name in the Plugin Manager must match the file in the `js/plugins` folder), a parameter has a typo, a notetag is written wrong, a damage formula contains a mistake, or a base plugin that the plugin needs isn't installed or isn't loaded above it. The plugin's own help section lists its required files, notetags and base plugins, and the [official RPG Maker blog's plugin guide](https://www.rpgmakerweb.com/blog/using-plugins-in-mz) tells you to reread it to rule out user error before anything else. It sounds too obvious to bother with, and it's the step people skip most.

The other quick check is the engine itself. In MV, an old copy of the core scripts can cause errors that look like plugin faults. A plugin author who writes an MV guide for plugin users suggests [comparing the version string near the top of `rpg_core.js`](https://qiita.com/triacontane/items/2e227e5b5ce9503a2c30) with the current release, and backing up before you replace any file. The same guide suggests reproducing the problem in a brand-new project. If it vanishes there, something in your project (often an edited core script) is responsible, not the plugin.

## Open the console and read the error

The console is where RPG Maker tells you what actually went wrong. During an MV playtest, [F8 opens Developer Tools](https://rpgmakerofficial.com/product/MV_Help/page/01_05.html), which work like the ones in Chrome. MZ works the same way: the [official MZ JavaScript course](https://rpgmakerofficial.com/product/mz/plugin/javascript/zikkou.html) has you press F8 at the title screen, then use the Console tab. Some setups also respond to F12 on the error screen, and many troubleshooting write-ups tell you to [copy the stack trace from the Console tab](https://fungamemake.com/archives/12097) when you ask for help.

A stack trace is the list of function calls that led to the crash, newest first. Read it like this:

1. The first line is the error message, for example a `TypeError` or `ReferenceError` and what it couldn't find.
2. The lines below name files and line numbers. In MV, the [second line usually shows the file where the error happened](https://qiita.com/triacontane/items/2e227e5b5ce9503a2c30), written like `SomePlugin.js:814`.
3. If that file is a plugin, open it at that line, or at least know which plugin to look at first.
4. If the file is an engine file (`rpg_objects.js`, `rmmz_objects.js`), a plugin probably passed it bad data, so keep reading further down the trace for a plugin name.

Don't count on the trace naming the culprit every time. Plugins that overwrite the same engine function can leave the trace pointing at the engine or at the wrong plugin. That's why the isolation method below is more reliable than staring at the trace.

When you ask someone else for help, paste the console text, not a photo of the red error screen. Mask anything personal (your folder path may include your username) before you post it.

### Logging your own checkpoints

If the error doesn't say enough, add your own breadcrumbs. Typing `console.log('Hello RPG Maker MZ')` in the console [runs JavaScript and prints the result without changing how the game behaves](https://rpgmakerofficial.com/product/mz/plugin/javascript/zikkou.html). Inside a plugin you're editing, put a `console.log` before and after the suspicious line and print the value you expect to be there. When the second message never appears, the crash happened in between.

The same course gives a warning worth repeating: don't practice JavaScript inside an event's Script command, because a syntax error there stops the game. Test small snippets in the console instead.

The developer tools also let you set breakpoints in the Sources tab, which pause the game at a chosen line so you can inspect values. Right-clicking a breakpoint lets you add a condition so it only pauses when something specific is true, which helps with code that runs every frame.

## Clear the Plugin Manager warnings first (MZ)

MZ's Plugin Manager checks your list for you. The [official blog advises](https://www.rpgmakerweb.com/blog/using-plugins-in-mz) looking at the warning area at the bottom as the first step when a plugin crashes. It flags duplicate plugins, MV plugins used in MZ, and incorrect plugin ordering.

The warning types are worth knowing by name, and each has a direct fix:

| Warning | What it means | Fix |
|---|---|---|
| Plugin may not support MZ | An MV plugin is loaded in an MZ project | Replace it with an MZ version, or convert it |
| Missing base plugin | A required plugin isn't installed | Install the base plugin it names |
| Must be placed before or after another plugin | Load order is wrong | Drag it to the correct position |
| Duplicate registration | The same plugin is in the list twice | Delete the extra entry |
| File cannot be loaded | The file is missing or renamed | Restore the file or fix the name |

The six-warning breakdown comes from the [MZ plugin tutorial](https://pdfcoffee.com/download/rpg-maker-mz-plugin-tutorial-pdf-free.html) (this table merges the two ordering warnings into one row). A game that crashes at boot with a plugin list full of warnings usually doesn't need deep debugging. It needs the list cleaned up.

MV has no warning panel, so you do the same checks by hand: scan the list for duplicates, check each plugin's header for required base plugins, and follow any load-order instructions in its help.

## Isolate a conflict by switching plugins off

Plugin conflicts happen when [several plugins overwrite the same engine function](https://rpgmakerofficial.com/product/mv/guide/011_001.html). Each plugin works alone, and the game fails when they run together. The official MV guide's check is to turn suspected plugins off one at a time until you find which pair fails together, and notes that some conflicts disappear just by changing the order in the Plugin Manager.

The full procedure, which fits MV and MZ equally:

1. Save your project and make a backup copy of the folder.
2. Open the Plugin Manager, select every plugin (Shift-click, or Ctrl+A), right-click and choose Turn OFF. Save.
3. Playtest the thing that crashed. If you have a battle or event that triggers it, use the event test or battle test rather than walking there every time. The official blog suggests a small "dev room" map where you copy the crashing event for quick testing.
4. If the error is gone, a plugin is involved. If it's still there, the cause is the engine, your own script calls, or your data, and you can stop hunting plugins.
5. Turn plugins back on in small batches, saving and testing after each batch. When the error returns, the last batch contains the cause.
6. Split that batch in half and repeat until you have one plugin, or a pair that only fails together.

The half-on, half-off approach (a binary search) is faster than one-by-one when you have 40 plugins. With 40 plugins, one-by-one means up to 40 test rounds. Halving gets you there in about six. A veteran MZ plugin developer on the RPG Maker forums makes the same point: the [stack trace rarely names the offending plugin](https://rpgmakerchat.com/threads/problems-with-plugins.154131/), so disabling and re-enabling is the dependable method.

### What a conflict looks like once you've found the pair

Swap their order first. If plugin A changes how damage is calculated and plugin B extends that same calculation, B often needs to load after A. Plugin help text usually states this. When two plugins both fully replace a function, order won't fix it, and you have to choose one or have one of them adjusted. If you write your own plugins, the official MV guide recommends [saving the original function and calling it](https://rpgmakerofficial.com/product/mv/guide/011_001.html) before you add new behavior, and wrapping your code in an immediately-invoked function so your variables stay private. Plugins written that way rarely collide.

### The "stack size exceeded" error

This one deserves a mention because it looks scary and has a short list of causes. It usually means a plugin was installed twice, two plugins use the same function name and sit in the wrong order, or a function calls itself with no way to stop. Nested common events that call each other in a loop can trigger it too. Because the engine ran fine before, something changed since the project last worked. That makes your most recent additions the first suspects, and the same off-and-on routine will find them.

## Check save files, versions and the MV/MZ mismatch

Two issues cause errors that no amount of console reading explains.

First, old saves. Some plugins can't work with a save file made before they were added, because the saved game doesn't contain the data the plugin expects. The [official blog](https://www.rpgmakerweb.com/blog/using-plugins-in-mz) tells you to test with a new save after adding a plugin. If the game only crashes when you load a file from last week, start a new game and see whether it still happens.

Second, version mismatches. Community troubleshooting threads regularly list outdated plugins or project files as a leading cause, along with typos in a parameter, notetag or formula, and malformed base code that a refresh of the engine files repairs. Update the plugin and the project's engine files together, not just one of them.

And then there's the engine mismatch. MV plugins often need adjusting to run in MZ, and the other way around, because MZ changed the engine's structure. If you want to keep a favorite MV plugin in an MZ project, our [MV-2-MZ Migrator](https://rpg-maker-plugins.itch.io/mv-2-mz-migrator/) is built to run and convert MV plugins in RPG Maker MZ, and the [MZ-2-MV Migrator](https://rpg-maker-plugins.itch.io/mz-2-mv-migrator/) goes the other direction as an MZ plugin converter. Either one clears up the mismatch warning at its root, so you aren't chasing symptoms.

[![MV-2-MZ Migrator \| Run & Convert MV Plugins in RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797876355359_mv-2-mz-migrator-run-convert-mv-plugins-in-rpg-maker-mz.png)](https://rpg-maker-plugins.itch.io/mv-2-mz-migrator/)

## Use debug mode to test your game logic

Some "plugin bugs" are really switch or variable problems. During a playtest, [F9 opens the Debug Screen](https://rpgmakerofficial.com/product/MV_Help/page/01_05.html), where you can flip switches and change variable values on the fly. The action button toggles a switch, and the left and right buttons (or L and R) change a variable. If a plugin command depends on a switch being on, you can set it here and see whether the plugin responds, without replaying the first hour of your game.

This is also the fastest way to test a fix. Set the switches and variables that put you right at the problem, run it, and watch the console.

## Confirm the fix

A fix isn't finished until you've tested it three ways. Start a new save and run the scenario. Load an old save and see whether it behaves the same, since players with existing files will do just that. Then turn the full plugin list back on and run the scenario once more, because a fix that works with one plugin enabled can fail again in the full list. Keep the F8 console open throughout. Red text means an error, and a clean console on all three runs is your sign you're done.

![Three tests for confirming a plugin fix](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797876432538_Three-tests-for-confirming-a-plugin-fix.jpeg)

Save a copy of the project folder before every round of changes. When a fix makes things worse, you want a quick way back.

## Where our plugins and tools fit in

If you're building with MV or MZ and don't want to code, the fewer moving parts in your plugin list, the less there is to debug. Our library has over 900 downloadable plugins for MV and MZ, from minigames to sound generators, built to be modular so you add one capability at a time. We keep them updated and answer support questions.

For a whole-project check on MZ, the [Project Doctor health check](https://rpg-maker-plugins.itch.io/project-doctor/) is free. If you want everything in one purchase, the [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) is 79.99 USD, one-off. You can browse the full catalog on our [itch.io storefront](https://rpg-maker-plugins.itch.io/).

[![MZ-2-MV Migrator | MZ Plugin Converter](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797876512176_MZ-2-MV-Migrator-MZ-Plugin-Converter-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/mz-2-mv-migrator/)

## Our perspective

> Debugging goes fastest when each plugin does one job and does it clearly. That's the reason we build our plugins around modularity: you add a capability like an animated travel scene, a minigame or a sound generator without touching code, and when something breaks, the list of suspects stays short.
>
> We'd tell any developer the same thing about workflow. Add one plugin at a time, save, test on a new save file, then add the next. Debugging happens in minutes when you know the last thing you changed.
>
> Compatibility between MV and MZ is the other big time sink, which is why we offer migrators for both directions. Teachers, hobbyists and small studios shouldn't have to rewrite a plugin to use it in their engine version.
>
> *RPG_Maker_Plugins*

## FAQ

### How do I enable debug mode in RPG Maker?

Start a playtest from the editor. Press F9 to open the Debug Screen, where you can change switches and variables, and F8 to open the developer tools and console. Both work in MV and MZ playtests.

### How do I find out which plugin is causing the error?

Read the second line of the stack trace in the F8 console, which often names a file. If it doesn't, turn all plugins off, confirm the error disappears, and re-enable them in small batches, saving and testing after each one. Split the batch that brings the error back until one plugin, or one pair, is left.

### Why does my game crash only on an old save?

Plugins added after a save was made may expect data the save doesn't contain. Start a new game with the plugin enabled. If the new save works, the old one needs to be replaced or the plugin removed from it.

### Can I use an MV plugin in MZ?

Sometimes, but MZ's Plugin Manager will warn you that the plugin may not support MZ, and it can crash at runtime. Replacing it with an MZ version or converting it, for example with our [MV-2-MZ Migrator](https://rpg-maker-plugins.itch.io/mv-2-mz-migrator/), removes the problem.

## Sources

- [Using Plugins in MZ, The Official RPG Maker Blog](https://www.rpgmakerweb.com/blog/using-plugins-in-mz)
- [How to Use Aid Tools, RPG Maker MV Help](https://rpgmakerofficial.com/product/MV_Help/page/01_05.html)
- [Quick JavaScript course, RPG Maker MZ plugin lessons](https://rpgmakerofficial.com/product/mz/plugin/javascript/zikkou.html)
- [Plugins, RPG Maker MV guide](https://rpgmakerofficial.com/product/mv/guide/011_001.html)
- [Plugin Tutorial for RPG Maker MZ](https://pdfcoffee.com/download/rpg-maker-mz-plugin-tutorial-pdf-free.html)
- [Isolating MV plugin problems, Qiita](https://qiita.com/triacontane/items/2e227e5b5ce9503a2c30)
- [How to ask for help when RPG Maker errors appear, FGMG](https://fungamemake.com/archives/12097)
- [MZ - Problems With Plugins, RPG Maker Forum Archive](https://rpgmakerchat.com/threads/problems-with-plugins.154131/)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
