---
layout: post
title: "Controller Button Icons: Best Packs for RPG Maker Games"
date: 2026-11-29
description: "Compare controller button icon packs for RPG Maker and indie games: platforms covered, styles, licenses and how to wire prompts into MV and MZ projects."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1795766848276_Hand-drawn-controller-icon-title-card.jpeg"
tags: ["controller button icons"]
source: babylovegrowth
---
# Controller Button Icons: Best Packs for RPG Maker Games

![Hand-drawn controller icon title card](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795766848276_Hand-drawn-controller-icon-title-card.jpeg)

The best way to get controller button icons into an RPG Maker game is to pair an icon set with a plugin that handles the input itself, so the right prompt shows up for the right device. For MZ developers, that means starting with our [JoyStick + Buttons + Haptic Feedback plugin](https://rpg-maker-plugins.itch.io/joystick-buttons-haptic-feedback/) and then choosing an icon pack that fits your art style and the platforms you target. Below: what the main packs include, how they differ, and how to choose.

## TL;DR

- Free, broad coverage: Kenney's Input Prompts pack holds 1,500+ icons across PlayStation, Xbox, Nintendo, Steam and more, released under CC0.
- Pixel art look: several small itch.io packs offer 16x16-style Xbox, PlayStation and Switch prompts for retro RPGs.
- UI-themed sets: Vryell's Controller & Keyboard Icons pack covers Switch, PlayStation, Xbox, keyboard, mouse and 30+ cursors.
- The icons are only half the job: a plugin that reads the gamepad is what makes prompts work in RPG Maker MZ.
- Check the license and the file format before you build your UI around any set.

## Table of Contents

- [What controller button icons do in an RPG](#what-controller-button-icons-do-in-an-rpg)
- [The options compared](#the-options-compared)
- [Our pick: pair the icons with an MZ input plugin](#our-pick-pair-the-icons-with-an-mz-input-plugin)
- [Kenney Input Prompts: the biggest free set](#kenney-input-prompts-the-biggest-free-set)
- [Vryell Controller & Keyboard Icons: a UI-themed pack](#vryell-controller-keyboard-icons-a-ui-themed-pack)
- [Pixel art packs for retro RPGs](#pixel-art-packs-for-retro-rpgs)
- [How to compare packs before you commit](#how-to-compare-packs-before-you-commit)
- [Putting icons into an RPG Maker MZ project](#putting-icons-into-an-rpg-maker-mz-project)
- [Which pack for which developer](#which-pack-for-which-developer)
- [Add the controller to the toolkit](#add-the-controller-to-the-toolkit)
- [Our perspective](#our-perspective)
- [FAQ](#faq)
- [Sources](#sources)

## What controller button icons do in an RPG

A controller button icon (also called an input prompt) is the small picture that tells the player which button to press: a green A on an Xbox pad, a cross on a PlayStation pad, a keyboard key on PC. In a menu-heavy RPG these prompts are everywhere: confirm and cancel hints on the title screen, shortcut hints in the battle menu, "Press X to talk" on the map, tutorial boxes, and the footers of custom scenes.

Getting them right matters for three reasons.

1. **Clarity.** Players who see a generic "OK" instead of their own button hesitate. Matching the icon to the device removes that pause.
2. **Polish.** Mismatched symbols, such as Xbox letters in a game played on a PlayStation pad, make a project feel unfinished.
3. **Accessibility.** Clear, consistent prompts help players who are learning a game's controls. If you want to see how other creators handle this, browse itch.io's list of games with configurable controls.

RPG Maker MV and MZ ship with keyboard and basic gamepad handling, but not with a library of console-specific icons. You bring your own art, then draw it into windows with a script or plugin. That is why the choice of pack and the choice of plugin go together.

## The options compared

The table sums up the three routes most RPG Maker developers take. Details follow below.

| Option | Devices covered | Style | Cost model | Best for |
|---|---|---|---|---|
| Our MZ plugin plus an icon set of your choice | Gamepad and on-screen buttons in MZ | Whatever set you load | Plugin sold on itch.io; icon set is your pick | MZ developers who want working input, not just pictures |
| Kenney Input Prompts | PlayStation, Xbox, Switch, Steam, Quest, keyboard, mouse and more | Clean, vector-friendly | Free, CC0 | Multi-platform prompts with no attribution |
| Vryell Controller & Keyboard Icons | Switch, PlayStation, Xbox, keyboard, mouse, 30+ cursors | UI-themed | Listed on itch.io | Themed UI kits |
| Small pixel art packs on itch.io | Xbox, PlayStation, Switch, keyboard | 16x16 pixel art | Low-cost paid packs | Retro-styled RPGs |

## Our pick: pair the icons with an MZ input plugin

An icon pack on its own is a folder of images. In RPG Maker MZ you still need something that knows which controller is connected, which button was pressed, and where to draw the matching picture. This is where our [JoyStick + Buttons + Haptic Feedback plugin for RPG Maker MZ](https://rpg-maker-plugins.itch.io/joystick-buttons-haptic-feedback/) fits: it is built for MZ and brings joystick and button input into your project, so your icons have something to respond to.

We build our plugins around modularity. You add one capability at a time, and you do not need heavy coding to do it. That is the approach we recommend for prompts too: install the input plugin first, test that every button registers, then drop in the icon set that matches your art direction. If you work on both MV and MZ, our wider library of MZ/MV plugins is on the [RPG Maker Plugins page](https://rpg-maker-plugins.itch.io/).

Icons look best when they match the rest of your game's art. Our shop also carries tilesheets, sprite assets and bundles, so you can keep the whole project's look consistent from the map to the menu.

![Our pick: pair the icons with an MZ input plugin](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795766880567_Our-pick-pair-the-icons-with-an-MZ-input-plugin.jpeg)

## Kenney Input Prompts: the biggest free set

If you need breadth, Kenney's pack named Input Prompts is the one most developers reach for. According to a [GameMakers report from May 2026](https://gamemakers.jp/article/2026_05_15_137358/), the pack contains more than 1,500 icons covering PlayStation 4 and 5, Xbox Series, Nintendo Switch (including Switch 2), Playdate, Steam Deck, Steam Controller, Meta Quest, Valve Index, plus keyboard and mouse. It downloads as SVG and PNG, includes a usage manual, and is released under CC0.

CC0 means the creator has dedicated the work to the public domain. You can use it in a commercial game without attribution, which [Kenney confirmed when releasing an earlier update](https://mastodon.gamedev.place/@kenney/112037630022759037). For a hobbyist or a small studio, that removes license tracking from your to-do list.

**Why it works in RPG Maker**

- SVG means you can export at any size. Export to PNG at the exact pixel size your windows need, so icons stay sharp at 816x624 and at larger custom resolutions.
- Having every platform in one set means a single, consistent visual language when you swap between Xbox and PlayStation prompts.
- Keyboard and mouse icons cover the PC side of your RPG without hunting for a second pack.

**Where to be careful**

The set is large, so decide early which devices you will actually support. Export only those, rename files with a clear scheme (for example `xbox_a.png`, `ps_cross.png`), and put them in your `img/system` folder or a plugin-specific folder. An organized folder is what lets a plugin pick the right image by device name.

## Vryell Controller & Keyboard Icons: a UI-themed pack

The Controller & Keyboard Icons pack on itch.io by Vryell is a UI-themed set. Its listing describes controller icons for Nintendo Switch, PlayStation and Xbox, PC keyboard and mouse icons, and more than 30 thematic cursors. That cursor collection is a nice extra for RPG menus, where a custom pointer is part of the feel.

Pricing and licensing change, so read the license on the pack's page before using it in a commercial release. One recent note from the creator: [Vryell announced](https://couchsky.app/u/vryell.bsky.social) that after a break from running the asset shop, everything would be made free on their itch.io page. Confirm the current terms on the pack page when you download.

This set suits developers who want icons and cursors that look like one designed interface rather than a generic icon sheet.

## Pixel art packs for retro RPGs

Many RPG Maker projects use pixel art, and a smooth vector prompt can look out of place next to 48x48 character sprites. That is why itch.io has a crowded category of pixel-style controller packs. A listing of low-cost controller and pixel art assets shows the range: a 16x16 minimalist monochrome input set, a pack of 98 pixel art icons for Xbox, PS4 and Switch gamepads plus keyboard and mouse, and a pack of animated pixel button prompts.

When picking a pixel pack, look at four things:

- **Grid size.** 16x16 icons scale cleanly by whole numbers (2x gives 32x32) and sit well in MZ's 48-pixel tile world.
- **Monochrome or colored.** Monochrome icons can be tinted in code or in an editor to match your palette. Colored icons mimic real controller faces.
- **Animation.** Animated prompts add life to tutorials, but they need a plugin that can play frames, not just draw a static image.
- **Coverage.** Confirm the pack includes the exact face buttons, triggers, bumpers, sticks and D-pad your game uses.

## How to compare packs before you commit

Use the same checklist for every set you consider.

### 1. Devices

List the controllers your players will plausibly use. A PC release on itch.io or Steam usually needs Xbox, PlayStation and keyboard at minimum. If you ship on more platforms, add Switch. You can see how widely players use each device by browsing itch.io's lists of games with Xbox controller support, PlayStation controller support, Joy-Con support and any gamepad support.

### 2. Style

Hold the icon next to your window skin and your font. Flat vector icons suit clean, modern UIs. Pixel icons suit sprite-based RPGs. A mismatch is the first thing players notice.

### 3. File format and size

SVG gives you freedom, PNG is ready to use. RPG Maker MZ loads PNG images, so a set that ships only as SVG needs an export step. Check the sizes: icons designed at 64 pixels look soft when upscaled.

### 4. License

CC0 needs no attribution. Other licenses may require credit, forbid redistribution of the raw files, or restrict commercial use. If you plan to resell or whitelabel your game assets, make sure the license allows bundling.

### 5. Integration

Ask how the icons will actually reach the screen. The icon sheet needs a naming scheme your plugin can read, and a way to switch between sets when the player changes device mid-game. This is the step where a dedicated input plugin saves hours.

## Putting icons into an RPG Maker MZ project

Here is a routine that works for most projects.

1. **Pick your target devices.** Decide on Xbox, PlayStation, Switch and keyboard before you export anything.
2. **Choose one icon set.** Mixing sets from different artists produces uneven line weights and colors.
3. **Export and name consistently.** Use PNG files with names that describe the device and the button. Keep them in a single folder.
4. **Install your input plugin.** Add the plugin to the Plugin Manager, set its parameters, and confirm that button presses register in a test map. With our MZ input plugin, this is where you set up joystick and button behavior.
5. **Draw prompts in text windows.** Show icons inside message boxes and menu help lines so prompts stay next to the actions they describe.
6. **Test on real hardware.** Plug in each controller type you support. Check confirm, cancel, menu and any custom actions.
7. **Credit where the license asks.** Add the credit line to your game's credits scene if the license requires it.

If you also care about sound feedback, our background music generators and sound tools are designed for RPG Maker developers who want audio to match the polish of their prompts.

## Which pack for which developer

**Solo hobbyist making a first game.** Take the free, broad set and a single plugin. You get all platforms covered and you avoid cost and attribution worries. Start with Kenney's Input Prompts for the icons and add input handling for MZ with our plugin.

**Educator building a classroom game.** Students may use all sorts of devices, including school laptops with keyboards and borrowed gamepads. Prefer a set with keyboard, mouse and one or two controller families. Clear, simple icons matter more than style. Our educational and historically themed minigames are designed for classroom use, and consistent prompts help students focus on the lesson, not the controls.

**Small studio shipping a commercial RPG.** Pay attention to the license and to the visual match. A custom or themed set, paired with a robust input plugin, gives you the most control. Our Lifetime Supporter Pass is available at 79.99 USD one-off if you want ongoing access to the shop's resources; see the [Lifetime Supporter Pass page](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) for what it covers.

**Retro pixel RPG.** Choose a 16x16 pixel pack and scale it by whole numbers to keep edges crisp.

![Which pack for which developer](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795766898681_Which-pack-for-which-developer.jpeg)

## Add the controller to the toolkit

We publish over 900 downloadable plugins for RPG Maker MV and MZ, from minigames to sound generators, and the controller side is one of the quickest wins for a polished game. Start with the MZ joystick and buttons plugin, then browse the rest of the library when you are ready to add features such as animated travel scenes or multiplayer capabilities.

[![JoyStick + Buttons + Haptic Feedback Plugin - RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1795766973169_JoyStick-Buttons-Haptic-Feedback-Plugin-RPG-Maker-MZ-CTA.jpeg)](https://rpg-maker-plugins.itch.io/joystick-buttons-haptic-feedback/)

The [RPG Maker Plugins shop](https://rpg-maker-plugins.itch.io/) lists plugins, minigame packs, background music generators and sprite bundles in one place, with some resources offered as pay-what-you-want downloads.

## Our perspective

> We make plugins, and we have one rule: a feature should be something you can add in a few minutes and understand right away. Controller prompts are a perfect example.
>
> The icon art is the visible part. The input handling is what makes it work. When developers treat them as two separate jobs, they get a clean result: pick the pack that fits your art, and add the plugin that makes the controller behave.
>
> That is why our MZ joystick and buttons plugin comes first in our advice. It gives your project the input layer. After that, any icon set you like can sit on top of it, whether it is a broad CC0 collection or a pixel pack built for a retro look.
>
> Our whole library is built the same way, as modules you drop in without a heavy coding background. Add what you need, skip what you do not, and keep building your world.
>
> *RPG_Maker_Plugins*

## FAQ

### Are controller button icons free to use in a commercial RPG Maker game?

It depends on the pack. Kenney's Input Prompts are released under CC0, so they can be used in commercial projects without attribution. Other packs carry their own licenses, so read the terms on each download page before release.

### Do I need a plugin to show controller icons in RPG Maker MZ?

Yes, in practice. The engine does not include console-specific icon libraries, so you need images plus a plugin to read the input device and draw the matching prompt. Our MZ joystick and buttons plugin is built for that kind of input work.

### Which controllers should I cover?

Most PC releases cover Xbox, PlayStation and keyboard. Add Nintendo Switch if you plan to support Joy-Con or Pro Controller players. You can check how players use each device on itch.io's lists of Xbox and PlayStation controller games.

### Should I use vector or pixel art icons?

Match your game's art. Vector icons such as SVG sets scale to any size, while 16x16 pixel icons fit retro tile-based looks. Whichever you pick, use one set across the whole interface.

## Sources

- [GameMakers: Input Prompts icon pack coverage (May 2026)](https://gamemakers.jp/article/2026_05_15_137358/)
- [Kenney's Input Prompts update announcement](https://mastodon.gamedev.place/@kenney/112037630022759037)
- [Vryell's announcement on Bluesky via Couch Sky](https://couchsky.app/u/vryell.bsky.social)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
