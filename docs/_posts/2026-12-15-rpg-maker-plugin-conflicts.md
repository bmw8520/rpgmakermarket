---
layout: post
title: "RPG Maker Plugin Conflicts: How to Find and Fix Them"
date: 2026-12-15
description: "Plugin conflicts in RPG Maker MV and MZ come down to load order, duplicates and overlapping code. Here's how to isolate the cause and fix it step by step."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1797174328938_Sketch-of-plugin-layers-framing-a-clear-title-area.jpeg"
tags: ["rpg maker plugin conflicts"]
source: babylovegrowth
---
# RPG Maker Plugin Conflicts: How to Find and Fix Them

![Sketch of plugin layers framing a clear title area](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797174328938_Sketch-of-plugin-layers-framing-a-clear-title-area.jpeg)

Your game ran fine yesterday, you added one more plugin, and now the battle screen lags, the menu is blank or the console shouts "Maximum call stack size exceeded". That's a plugin conflict, and in most projects it comes down to load order, a duplicate install or two plugins editing the same piece of the engine. You can find the culprit in about twenty minutes with a fixed routine. You'll also see conflicts far less often if you build on plugins designed to be modular, which is how we make ours for MV and MZ.

## TL;DR

- A conflict happens when two plugins rewrite or extend the same part of the engine, so each works alone but they fail together.
- Turn every plugin off, then re-enable them in halves to find the pair. Save the project before each test.
- Try reordering in the Plugin Manager first (it runs top to bottom), then follow the author's placement notes.
- Test on a new save, because old saves can hide or cause errors.
- Keep the plugin list short and favor plugins built to work together.

## Table of Contents

- [What a conflict actually is](#what-a-conflict-actually-is)
- [Check the easy causes before hunting](#check-the-easy-causes-before-hunting)
- [Isolating the conflict step by step](#isolating-the-conflict-step-by-step)
- [Fixing it: order first, then everything else](#fixing-it-order-first-then-everything-else)
- [Keeping conflicts away in the first place](#keeping-conflicts-away-in-the-first-place)
- [Getting help when it still won't budge](#getting-help-when-it-still-wont-budge)
- [Our plugins and a conflict-light setup](#our-plugins-and-a-conflict-light-setup)
- [Our view](#our-view)
- [FAQ](#faq)
- [Sources](#sources)

## What a conflict actually is

RPG Maker's engine is a set of core scripts. A plugin changes the game by rewriting or adding to functions inside them. According to the [official MV guide](https://rpgmakerofficial.com/product/mv/guide/011_001.html), a conflict occurs when several plugins rewrite or append to the same place, which causes problems that never show up when each plugin runs alone. Conflicts are likeliest between plugins that do similar jobs, such as two battle systems or two menu replacements.

Two patterns cause most of the trouble, as described in a [plugin-conflict-finder release thread](https://forums.rpgmakerweb.com/threads/release-rpgmaker-plugin-conflict-finder-automatically-find-conflicts-between-plugins.170277/) on the RPG Maker forums. In an overwrite, one plugin completely replaces a function another plugin relies on, so the second plugin does nothing or throws an error. Reordering helps if one plugin wraps the function and the other replaces it, but not if both replace it. In an outdated original, a plugin saves a reference to an inherited method, then another plugin changes the parent method, and the first plugin keeps calling the stale version. Reordering often fixes that too.

The symptoms vary: crashes at startup, a feature that silently does nothing, frame rate that sinks during battle, or the "Maximum call stack size exceeded" error. A [forum answer on that error](https://forums.rpgmakerweb.com/threads/problems-with-plugins.154131/) says it usually means a plugin was installed twice, or two plugins use the same function name and are incompatible or in the wrong order. It can also come from a recursive function with no stopping condition.

![What a conflict actually is](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797174404965_What-a-conflict-actually-is.jpeg)

## Check the easy causes before hunting

A lot of "conflicts" aren't conflicts. Spend two minutes here first.

Open the Plugin Manager and read the warnings. The [official MZ plugin guide](https://rpgmakerofficial.com/product/mz/plugin/start/dounyu.html) lists five: a plugin may not support MZ, a required base plugin is missing, a plugin must be ordered before or after another, a plugin is registered twice, or a plugin file can't be loaded because it was deleted after registration. Each has a direct fix: install the base, reorder, delete the duplicate, or restore the file.

Then check the version. MV and MZ plugins are [mostly not compatible by default](https://forums.rpgmakerweb.com/threads/mv-and-mz-plugin-compatibility.127075/). MV plugin commands don't work in MZ out of the box, and the `@target MZ` tag only silences a warning in the Plugin Manager without changing how the game runs. If you converted an MV project, a leftover MV index.html can cause errors such as "Cannot read property GLTexture of undefined", according to a [forum thread on converting plugins](https://forums.rpgmakerweb.com/threads/compatibility-of-mv-and-mz-plug-ins.163551/).

Next, read the plugin's Help text. The [official RPG Maker blog](https://www.rpgmakerweb.com/blog/using-plugins-in-mz) recommends rereading it once you've isolated a plugin, since the cause is often an instruction you skipped or a parameter you set wrong. Put the file in the project's js/plugins folder and don't rename it unless told to, because other plugins may look for it by name. Open it in a text editor if you suspect a garbled download.

Last, test on a new game. Some plugins don't work with older save data that predates them, so load-game tests can show errors that a fresh start doesn't.

## Isolating the conflict step by step

This is the routine, and it works the same in MV and MZ. A [Steam community tech-support answer](https://steamcommunity.com/app/363890/discussions/1/1660069015232411122/) and the official blog describe the same core idea.

### 1. Save and back up

Battle tests and event tests don't auto-save, so save the project and copy the folder. Never edit the core scripts to fix this; the [forum new-user manual](https://forums.rpgmakerweb.com/threads/the-ultimate-new-user-manual.174688/) points out that engine updates rewrite them and wipe your changes.

### 2. Turn everything off

In Tools > Plugin Manager, select all plugins, right-click and choose Turn OFF. Save, then run the game. If the error is still there, it isn't a plugin problem. Look at your events, notetags or the core scripts, and try the same scenario in a fresh project to rule out edited engine files.

If the error is gone, a plugin is responsible.

### 3. Halve the list

Turn half the plugins back on and test. If it fails, the culprit is in that half, so switch off half of those. If it works, enable half of the remaining ones. Repeat until you're down to one or two. This halving method, laid out in a [Japanese guide by plugin author triacontane](https://qiita.com/triacontane/items/2e227e5b5ce9503a2c30), beats one-by-one testing once you pass about fifteen plugins, since 32 plugins take five rounds instead of up to 32.

![Plugin-halving tests reduce 32 plugins in five rounds](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797174380012_Plugin-halving-tests-reduce-32-plugins-in-five-rounds.jpeg)

Keep the order intact while you do this. Disabling and re-enabling doesn't move plugins, but dragging them around mid-test muddies the result.

### 4. Read the error

Press F8 (or F12 in MZ's playtest on some setups) to open the developer tools and read the Console. The second line of a stack trace usually names the file where the error happened, according to the same Qiita guide. That file is your suspect even if the other half of the pair is still unknown.

### 5. Confirm it's a pair

Turn the suspected plugins off one at a time. If each works alone but they fail together, you've found the official definition of a conflict. If a single plugin fails alone, re-download it, check its Help for a base plugin it needs, and check your parameters for typos.

## Fixing it: order first, then everything else

Plugins run from the top of the list down, so the Plugin Manager order decides who wins. The official MV guide's first remedy is changing that order and following any placement notes from the author, such as "place below plugin X".

A useful rule, from a [forum thread on plugin order](https://forums.rpgmakerweb.com/threads/plugin-order.173384/): when two plugins overwrite the same function, the last one in the list takes effect. If one plugin replaces a function and another wraps it, put the replacing plugin first so the wrapper patches the changed version. All plugin code loads before the game runs, so a plugin can call functions defined by one below it.

There's no universal above-or-below law. A [2019 forum discussion](https://forums.rpgmakerweb.com/threads/how-to-go-about-finding-using-testing-plugin-compatibility.105570/) says it depends on how each plugin was written, so if the first order fails, swap the pair and test again.

MZ plugins can declare their own requirements, which prevents many conflicts. According to a [plugin tutorial for MZ](https://pdfcoffee.com/download/rpg-maker-mz-plugin-tutorial-pdf-free.html), `@base` names a required base plugin, `@orderAfter` names a plugin that must sit above, and `@orderBefore` one that must sit below. The Plugin Manager warns you when these aren't met, so treat those warnings as instructions.

If reordering doesn't work, the official guide gives two more options: report it to the plugin's author with details, or swap one of the pair for a plugin that does the same job without clashing. Also remove plugins you aren't using. Fewer plugins means fewer places for a clash.

One caution on automatic tools. A community conflict finder can flag overlaps, but the [same release thread](https://forums.rpgmakerweb.com/threads/release-rpgmaker-plugin-conflict-finder-automatically-find-conflicts-between-plugins.170277/) has a user reporting that its suggested order put core plugins beneath their feature plugins and broke a project. Large plugin suites intentionally overwrite each other, so a flagged overlap isn't always a bug. Use such a tool as a hint, then test by hand.

## Keeping conflicts away in the first place

Nobody guarantees that plugins from different authors will cooperate. Authors have no obligation to test against each other, and the same forum discussion says each developer is responsible for testing their own plugin list. Incompatibilities most often appear when two plugins modify the same thing, like two menu plugins.

So the habits that matter are practical ones:

- Add one plugin at a time and run a new-game test after each.
- Don't stack two plugins that redo the same system (two battle engines, two menus).
- Prefer plugins from one source with a shared structure, since a universal compatibility list for thousands of plugins is impossible, as a forum veteran argues in that thread.
- Leave low-numbered switches and variables (often 1 to 10) alone, since some plugins claim them.
- Ask whether each feature is worth another possible conflict.

That third habit is where modular design pays off. Our catalog of over 900 plugins for MV and MZ is built around modularity: you add a specific capability, such as animated travel scenes or multiplayer, without extensive coding. Minigames and generators arrive as self-contained pieces, so they have little reason to touch your battle or menu code. Our positioning is ease of integration and compatibility with MV and MZ, and we keep updating the library.

## Getting help when it still won't budge

If you've isolated a pair and reordering doesn't help, write a report an author can act on. Gather the exact error text and what you were doing when it appeared, what you expected, step-by-step reproduction instructions and the results of your isolation tests. Copy the stack trace from the Console tab; per the Qiita guide, a screenshot of the in-game error screen tells the author little. A [classic forum thread on asking for plugin help](https://rpgmakerchat.com/threads/helping-others-help-you-with-plugin-issues.46344/) adds: link the plugin's page, disclose any edits you made, and include a screenshot of your Plugin Manager list when it helps.

Be aware that the [official MV guide](https://rpgmakerofficial.com/product/mv/guide/011_001.html) treats user-made plugins as largely outside official support, so the author is who you ask.

## Our plugins and a conflict-light setup

If you're building a project from scratch, start with a short list from one library. Our [store](https://rpg-maker-plugins.itch.io/) carries MZ and MV plugins, a minigame collection for MZ, background music generators and tilesheet and sprite bundles. For a feature like online play, the [Multiplayer Integration Plugin](https://rpg-maker-plugins.itch.io/multiplayer/) for MZ adds it as one module. The [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) is $79.99 one-off.

[![RPG Maker MZ - Multiplayer Integration Plugin](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797174458580_RPG-Maker-MZ-Multiplayer-Integration-Plugin-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/multiplayer/)

If a conflict involves one of our plugins, send us the details from the previous section and we'll look at it. We offer customer support and ongoing updates.

## Our view

> Most conflict hunts we'd like you to skip. The cheapest fix is a project with fewer overlapping plugins, each one doing a clear job.
>
> That's why we build around modularity. You pick the capability you want, drop it in, and keep working on your game instead of reading stack traces. Our library of 900+ plugins covers minigames, sound and music generators and gameplay add-ons for MV and MZ, made so non-coders can add features quickly.
>
> Keep your list short, add one plugin at a time, and test on a new game each time. Do that and the routine above becomes the exception.
>
> *RPG_Maker_Plugins*

## FAQ

### Does plugin order really matter in RPG Maker?

Yes. Plugins run from top to bottom in the Plugin Manager, so when two replace the same function, the lower one wins. Follow any "place after" note from the author, and if it still fails, swap the pair and retest.

### Can I use MV plugins in MZ?

Sometimes, but not reliably. They're mostly incompatible by default, MV plugin commands don't work in MZ, and a single difference in the core scripts can break a plugin. The `@target MZ` tag only hides a warning.

### What does "Maximum call stack size exceeded" mean?

Usually a plugin is installed twice, or two plugins share a function name and are in the wrong order. Check the Plugin Manager for duplicates first, then reorder the suspects.

### Why does my fix work on a new game but not my old save?

Some plugins don't work with save data made before they were added. Start a new game for every test, and only trust a result from an old save once the new game runs clean.

## Sources

- [Official MV guide: Plugins (RPG Maker)](https://rpgmakerofficial.com/product/mv/guide/011_001.html)
- [Official MZ plugin guide: installing plugins](https://rpgmakerofficial.com/product/mz/plugin/start/dounyu.html)
- [Using Plugins in MZ, official RPG Maker blog](https://www.rpgmakerweb.com/blog/using-plugins-in-mz)
- [Plugin conflict finder release thread, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/release-rpgmaker-plugin-conflict-finder-automatically-find-conflicts-between-plugins.170277/)
- [Problems With Plugins, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/problems-with-plugins.154131/)
- [MV and MZ plugin compatibility, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/mv-and-mz-plugin-compatibility.127075/)
- [Compatibility of MV and MZ plug-ins, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/compatibility-of-mv-and-mz-plug-ins.163551/)
- [The Ultimate New User Manual, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/the-ultimate-new-user-manual.174688/)
- [Steam community plugin troubleshooting answer](https://steamcommunity.com/app/363890/discussions/1/1660069015232411122/)
- [Plugin isolation guide by triacontane, Qiita](https://qiita.com/triacontane/items/2e227e5b5ce9503a2c30)
- [Plugin Order thread, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/plugin-order.173384/)
- [Testing plugin compatibility thread, RPG Maker Forums](https://forums.rpgmakerweb.com/threads/how-to-go-about-finding-using-testing-plugin-compatibility.105570/)
- [Plugin Tutorial for RPG Maker MZ](https://pdfcoffee.com/download/rpg-maker-mz-plugin-tutorial-pdf-free.html)
- [Helping others help you with plugin issues](https://rpgmakerchat.com/threads/helping-others-help-you-with-plugin-issues.46344/)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
