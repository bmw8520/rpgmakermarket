---
layout: post
title: "RPG Maker MV Menu Plugins Compared: Find the Right Fit"
date: 2026-12-01
description: "Compare RPG Maker MV menu plugins by layout, commands and setup, and see where our MZ/MV library and RivetForge UI fit your project's menu."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1795939248956_Sketch-framed-title-card-for-menu-plugin-comparison.jpeg"
tags: ["rpg maker mv menu plugin"]
source: babylovegrowth
---
# RPG Maker MV Menu Plugins Compared: Find the Right Fit

![Sketch-framed title card for menu plugin comparison](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795939248956_Sketch-framed-title-card-for-menu-plugin-comparison.jpeg)

The default RPG Maker MV menu works, but it looks like every other MV game. A menu plugin fixes that by changing the layout, the commands, or both. The best pick depends on what you need. Do you want to add or hide commands, redesign the look, or build a full custom screen? Below we compare the most-used MV menu plugins on those jobs. We also show where our library at [RPG Maker Plugins on itch.io](https://rpg-maker-plugins.itch.io/) fits, with MZ/MV plugins, a character-screen and HUD tool for MZ, and a Lifetime Supporter Pass for developers who keep building.

## TL;DR

- Pick by job: **command control** (add, remove, hide items), **visual layout** (backgrounds, portraits, transparency), or a **full custom screen** (HUD and character sheet).
- Command managers such as Yanfly's Main Menu Manager handle the first job. AltMenuScreen3 handles the second.
- MV and MZ run on different internal code. A plugin that overrides core menu processes should be treated as MV-only.
- Our MZ/MV plugin library covers modular add-ons, and RivetForge UI gives MZ projects a drag-and-drop HUD and character screen.
- Install order matters: menu plugins that touch the same scene should be tested one at a time.

## Table of Contents

- [Why the menu deserves a plugin](#why-the-menu-deserves-a-plugin)
- [Three kinds of menu plugin](#three-kinds-of-menu-plugin)
- [The main MV menu options compared](#the-main-mv-menu-options-compared)
- [How to choose](#how-to-choose)
- [Installing a menu plugin in MV](#installing-a-menu-plugin-in-mv)
- [A starter setup that works](#a-starter-setup-that-works)
- [Perspective](#perspective)
- [Where to start with our catalog](#where-to-start-with-our-catalog)
- [Common mistakes to avoid](#common-mistakes-to-avoid)
- [FAQ](#faq)
- [Sources](#sources)

## Why the menu deserves a plugin

Players open the menu constantly. They check items, equip gear, read status and save. A clean menu makes the whole game feel finished. One Japanese RPG Maker practitioner makes this point in a [September 2023 plugin roundup](https://note.com/good_llama759/n/n99b3738c2039?hl=en): a menu that is clean and easy to read earns a reputation for being easy to play and fun. That is why menu plugins deserve the same attention as battle or system plugins.

For indie developers, hobbyists and small studios, the menu is also the cheapest place to make a project look different. For educators, it is where a lesson game shows scores, glossary entries or progress without extra coding.

## Three kinds of menu plugin

Before comparing names, sort your goal into one of three groups. Most disappointment comes from buying a visual plugin when you needed command control, or the reverse.

1. **Command managers.** They change what the main menu lists: new entries, removed entries, entries that appear only when a story switch is on.
2. **Layout and style plugins.** They change how the menu looks: transparent windows, background images, character portraits, side-view sprites.
3. **Full screen builders.** They replace menu scenes, such as a character sheet or HUD, with a designed interface.

A switch in RPG Maker is a simple on/off flag your story events set, for example "met the blacksmith." Command managers read those flags to show or hide menu items.

## The main MV menu options compared

| Option | Best for | What it changes | Setup level |
|---|---|---|---|
| Our MZ/MV plugin library | Adding modular features around your menu without coding | Individual plugins you drop in and enable | Plugin Manager, parameters |
| RivetForge UI (MZ) | A drag-and-drop HUD and character screen | HUD and character screen | Plugin Manager, visual layout |
| Yanfly Main Menu Manager | Command control | Add, remove, hide, disable commands | Plugin Manager parameters |
| AltMenuScreen3 | Visual restyle | Windows, backgrounds, portraits | Plugin Manager parameters |
| PKD PhoneMenu | A phone-style menu | Whole menu concept | Parameters plus image setup |
| CGMV Custom Menu Commands | Swappable commands | Command list | Plugin Manager parameters |

The table groups the options by job. Details on each follow.

### Our MZ/MV plugin library: modular additions

Our catalog has over 900 downloadable plugins for RPG Maker MV and MZ, built around modularity: you add one capability at a time and leave the rest out. That suits a menu, because you rarely want to rebuild the whole thing. You want one more feature, such as a minigame launched from a menu command, a sound generator for menu cues, or a bundle of tilesheet and sprite assets to style your screens.

The approach is made for people who would rather not write code. Browse the [MZ/MV plugins and bundles](https://rpg-maker-plugins.itch.io/) and pick only what your menu needs. Mix them with a command manager and you get a menu that is yours without being a coding project.

### RivetForge UI: a designed screen for MZ projects

If your project is on MZ, or you are moving there, [RivetForge UI](https://rpg-maker-plugins.itch.io/rivetforge-ui/) is our drag-and-drop HUD plus character screen for RPG Maker MZ. It is the full-screen-builder route: instead of tuning parameters on a stock window, you lay out the interface visually. It is our pick when the menu is a design feature of your game, not just a list of commands.

### Yanfly Main Menu Manager: command control

Yanfly's Main Menu Manager has been a standard since 2015. Its [plugin listing](https://wiki.biligame.com/rpgmaker/Yanfly%E5%9F%BA%E7%A1%80%E6%8F%92%E4%BB%B6) describes it as a way to add, remove, hide, show, enable and disable menu commands from the Plugin Manager. A [forum thread of favorite menu plugins](https://rpgmakerchat.com/threads/favorite-menu-plugins.172857/) adds that it can turn common events into menu choices and hide or disable choices based on switches. A common event is a reusable script of event commands. Linking one to a menu entry is how you build an "Auto-Heal" or a bestiary button.

This is the plugin to use when your goal is control over the list. It does not redesign the look.

### AltMenuScreen3: restyling the stock menu

AltMenuscreen3 is credited to Triacontane, Yoji Ojima and Sasuke Kannazuki. According to the [September 2023 roundup](https://note.com/good_llama759/n/n99b3738c2039?hl=en), it brings transparent menu windows, a background image per scene and bust-up portraits of party members. It is the usual answer when you want the menu to look like a visual novel or a character-driven game, and the top-ranked tutorial for this keyword covers exactly this plugin.

The same roundup lists smaller touches that work well alongside a restyle: side-view battler sprites that react in the menu, a map name and play time display, and a TP display in the camp menu.

![AltMenuScreen3: restyling the stock menu](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795939324379_AltMenuScreen3-restyling-the-stock-menu.jpeg)

### PKD PhoneMenu and CGMV Custom Menu Commands

The forum thread calls PKD PhoneMenu the most advanced option it mentions, replacing the menu with a phone-style interface. It suits modern or mystery settings. CGMV Custom Menu Commands is named there as a comparable alternative for swappable commands. Both are worth a look if the stock list layout does not fit your genre.

## How to choose

Use these questions in order.

1. **Which engine is the project on?** MV and MZ have different internal code. Plugins that override existing processes, which most menu plugins do, should generally be assumed incompatible across engines, according to [one developer's guide to using MV plugins in MZ](https://note.com/leveljustice_fan/n/n771730baa055?hl=en). Additive plugins may still work, and a community project reportedly maps roughly 300 English MV plugins into MZ, though some layouts may break. Pick plugins listed for your engine.
2. **Do you need to change commands, looks, or both?** One plugin per job keeps things simple.
3. **Who will maintain it?** If you want a hands-off setup, choose plugins with a parameter panel and no scripting.
4. **Is this a commercial or classroom project?** Check the license on each plugin page before release. Our resources include whitelabel-ready options for commercial use or resale.
5. **How many menu plugins are you stacking?** Every extra one that touches the same scene adds a place where things can clash.

## Installing a menu plugin in MV

The process is the same for nearly every MV plugin, and a [step-by-step plugin guide](http://arcthunder.blogspot.com/p/how-to-install-plugins.html) shows it:

1. Download the plugin file, which ends in .js.
2. Paste it into the js/plugins folder inside your project.
3. Open the project in MV, then open the Plugin Manager.
4. Double-click an empty row, choose the plugin from the dropdown and press OK.
5. Set its parameters, then save.

Order matters in the list. A plugin that builds on another must sit below it, and you can drag rows to reorder. Add menu plugins one at a time and playtest after each. If the menu breaks, you know exactly which plugin did it.

### Customizing without code

Most menu plugins expose their options as parameters in the Plugin Manager: command names, switch conditions, image file names. Place any background or portrait images in your project's img folders and type the file names into the parameters. The common-event trick covers custom commands: build the event, then point a menu entry at it.

![Menu customization workflow from parameters to command](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795939283946_Menu-customization-workflow-from-parameters-to-command.jpeg)

Working with a modular library keeps this low-risk. Each plugin does one thing, so a mistake stays contained.

## A starter setup that works

Here is a combination that fits a small RPG:

- A command manager to remove entries you do not use and add a Quests or Bestiary entry through a common event.
- A layout plugin for background art and portraits.
- One modular add-on from our library that a menu command opens, such as a minigame, to give players a reason to visit the menu.

For an educational game, the same logic applies. Add a menu entry that opens a quiz or a historical timeline, and you have a classroom tool without touching the engine's code. Our catalog includes historically themed and STEM minigames designed for this use.

## Perspective

> We build for people who want to ship a game, not study JavaScript. That shapes how we think about menus.
>
> A menu is the most-used screen in an RPG, so it should be treated as part of the design, not an afterthought. We favor modular plugins: add one capability, enable it, and move on. That is why our library is organized into plugins, minigames, music generators and asset bundles that you combine as your project grows.
>
> Compatibility is the first thing we think about. Our plugins are made for RPG Maker MV and MZ, and we keep supporting them with updates and responsive customer support. A dedicated community of users shares feedback and ideas back to us.
>
> If you want your menu to carry the look of your game, start with the screen you want players to remember, then add commands around it.
>
> *RPG_Maker_Plugins*

## Where to start with our catalog

Open the [RPG Maker Plugins storefront](https://rpg-maker-plugins.itch.io/) and look at the MZ/MV plugins, the MZ minigame collection, the background music generators and the tilesheet and sprite bundles. Some resources are pay-what-you-want, so you can start small. Developers who expect to use a lot of our work can look at the [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/), a one-off $79.99 plan.

If your game is on MZ and the menu is the feature you care about, [RivetForge UI](https://rpg-maker-plugins.itch.io/rivetforge-ui/) gives you the HUD and character screen in one package.

[![RivetForge UI — Drag & Drop HUD + Character Screen for RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795939376472_RivetForge-UI-Drag-Drop-HUD-Character-Screen-for-RPG-Maker-MZ-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/rivetforge-ui/)

## Common mistakes to avoid

- **Stacking two plugins that restyle the same window.** Choose one for layout.
- **Ignoring plugin order.** Dependencies go above the plugins that need them.
- **Copying an MV plugin into MZ and expecting it to work.** Override-style plugins usually will not, as noted above.
- **Forgetting the license.** If you sell your game or a classroom product, confirm the terms for each plugin first.
- **Overbuilding.** A menu with fifteen commands slows players down. Keep to what the game needs.

## FAQ

### What is the best RPG Maker MV menu plugin?

It depends on the job. For command control, a manager such as Yanfly's Main Menu Manager is the common choice. For a visual restyle, AltMenuScreen3 is popular. For a designed HUD and character screen on MZ, we recommend RivetForge UI.

### Can I make a custom menu without coding?

Yes, for most goals. Plugins expose settings in the Plugin Manager, and common events let you attach custom commands to the menu. Our modular plugins are built so non-coders can add features one at a time.

### Will an MV menu plugin work in MZ?

Not reliably. MV and MZ use different internal code, so plugins that override existing processes should be assumed incompatible. Additive plugins sometimes work. Choose plugins listed for the engine you use.

### Does plugin order matter?

Yes. Plugins are loaded top to bottom in the Plugin Manager, and one that depends on another must come after it. Add menu plugins one at a time and playtest as you go.

### Can I use menu plugins in a commercial game?

Often, but the terms are set per plugin, so read the license on each page. Our catalog includes whitelabel-ready resources for commercial use or resale.

## Sources

- [Plugin Introduction 4, P-chanII (note.com, 2023)](https://note.com/good_llama759/n/n99b3738c2039?hl=en)
- [Favorite Menu Plugins, RPG Maker Forum Archive](https://rpgmakerchat.com/threads/favorite-menu-plugins.172857/)
- [Using RPG Maker MV Plugins in MZ (note.com)](https://note.com/leveljustice_fan/n/n771730baa055?hl=en)
- [Yanfly base plugins list, rpgmakerWIKI](https://wiki.biligame.com/rpgmaker/Yanfly%E5%9F%BA%E7%A1%80%E6%8F%92%E4%BB%B6)
- [How to install plugins (Khas' Blog)](http://arcthunder.blogspot.com/p/how-to-install-plugins.html)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
