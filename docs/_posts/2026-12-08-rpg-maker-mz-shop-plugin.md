---
layout: post
title: "RPG Maker MZ Shop Plugins: How to Pick the Right One"
date: 2026-12-08
description: "Compare RPG Maker MZ shop plugin options: rule-based shopkeepers, premium currency shops, bundles and built-in tools, plus setup tips and text color codes."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1796542515542_Hand-drawn-shop-icons-frame-a-clear-title-area.jpeg"
tags: ["rpg maker mz shop plugin"]
source: babylovegrowth
---
# RPG Maker MZ Shop Plugins: How to Pick the Right One

![Hand-drawn shop icons frame a clear title area](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796542515542_Hand-drawn-shop-icons-frame-a-clear-title-area.jpeg)

The best RPG Maker MZ shop plugin is the one that matches the kind of shop your game actually needs: a merchant whose stock changes with story rules, or a storefront that runs on a premium currency. We build both kinds, [Master Merchant Shops MZ](https://rpg-maker-plugins.itch.io/master-merchant-shops/) for rule-based shopkeepers and [Cash Shop Core](https://rpg-maker-plugins.itch.io/cash-shop-core/) for a premium currency shop, and this guide shows how to choose between them, what else is out there, and how to install any shop plugin without breaking your project.

## TL;DR

- Decide the shop type first: a classic town merchant, a merchant with rules, or a premium-currency storefront. Each needs a different plugin.
- For rule-based shopkeepers, start with Master Merchant Shops MZ. For a premium currency shop, start with Cash Shop Core.
- Install one shop plugin at a time, in a copy of your project, and test the shop screen after each addition.
- Plugin order matters. Anything that touches windows or text should be tested together before you build content on top.
- Text colors in shop item names use the same escape codes as dialogue, and a color add-on can extend them.

## Table of Contents

- [What MZ's built-in shop does, and where a plugin takes over](#what-mzs-built-in-shop-does-and-where-a-plugin-takes-over)
- [The kinds of MZ shop plugin you'll run into](#the-kinds-of-mz-shop-plugin-youll-run-into)
- [How the options compare](#how-the-options-compare)
- [Installing and configuring a shop plugin](#installing-and-configuring-a-shop-plugin)
- [Text colors in shop item names](#text-colors-in-shop-item-names)
- [Picking by project type](#picking-by-project-type)
- [Get the shop and the rest of the toolkit](#get-the-shop-and-the-rest-of-the-toolkit)
- [Our view on shops in RPG Maker](#our-view-on-shops-in-rpg-maker)
- [FAQ](#faq)

## What MZ's built-in shop does, and where a plugin takes over

RPG Maker MZ ships with a Shop Processing event command. You list items, weapons and armor, set prices, and the player gets a buy/sell window with gold. That covers a lot of games: one village, one weapon seller, a few potions.

The trouble starts when your design asks for more. Maybe the blacksmith should only stock a steel sword after the player finishes a quest. Maybe a merchant should raise prices when the player's reputation drops. Maybe you want a gem store that sells cosmetic items for a currency the player earns slowly. With the default command, each of those means a pile of conditional branches and duplicated event pages, and you end up maintaining ten near-identical shops by hand.

A shop plugin moves that logic out of your events and into one place. You describe the rules once and every shopkeeper that uses them behaves consistently. That's the real benefit, more than a prettier window.

## The kinds of MZ shop plugin you'll run into

Search for MZ shop plugins and you'll find four broad types. Knowing which one you're looking at saves hours.

### Rule-based shopkeepers

These plugins let a merchant's stock, availability and prices follow conditions you set: story progress, switches, variables, items the player owns. This suits RPGs with long campaigns, where a town should feel different at hour 2 and hour 20. [Master Merchant Shops MZ](https://rpg-maker-plugins.itch.io/master-merchant-shops/) is our plugin for exactly this, built around rule-based shopkeepers, so you don't need to rebuild a shop event every time the story moves on.

[![Master Merchant Shops MZ — Rule-Based Shopkeepers](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796542472149_master-merchant-shops-mz-rule-based-shopkeepers.png)](https://rpg-maker-plugins.itch.io/master-merchant-shops/)

### Premium currency storefronts

A second currency, separate from gold, changes how a shop feels. Players spend gems, tokens or credits on special goods, and gold stays for the everyday economy. [Cash Shop Core](https://rpg-maker-plugins.itch.io/cash-shop-core/) is our premium currency shop for MZ. It fits games with a battle-pass feel, a collector's boutique, or a mobile-style loop in a single-player RPG.

### Visual and layout shop plugins

Some plugins mostly reskin the shop. Creators on the market post themes, hover images, slide animations and pulse effects, and one popular scene-replacement plugin updated in January 2026 lets items, weapons or armor act as currency. These make a shop look distinctive, but they usually leave the stock logic to you.

### Bundles with a shop among many tools

Some sellers package a shop with crafting, minigames and menu systems in one large pack. A bundle makes sense when you want a lot of systems from one author and you'll use more than the shop. If all you need is a merchant, a single focused plugin keeps your plugin list shorter, and a short list is easier to debug.

## How the options compare

| Need | Best-fit type | Our pick |
|---|---|---|
| Merchants whose stock changes with story or conditions | Rule-based shopkeeper plugin | Master Merchant Shops MZ |
| A second, premium currency | Premium currency shop | Cash Shop Core |
| One village shop, fixed stock | MZ's built-in Shop Processing | Built-in command |
| New look for the shop window only | Visual/layout plugin | Pair with either plugin above |
| Many systems at once | Large bundle | Browse the full library |

If you can't decide between the first two, ask what the player does with the shop. If they come back to the same merchant across the whole game and expect it to react to what they've done, you want rules. If the shop is a place to spend something special they've earned, you want a premium currency. Plenty of games want both, and the two plugins cover different jobs, so choosing one doesn't rule out the other.

Prices vary across creators and change over time, so check the listing page before you buy. Our own listing pages show the current price for each plugin. The one price we publish across the library is the [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) at 79.99 USD, one-off.

## Installing and configuring a shop plugin

The steps are the same for almost any MZ plugin, and the mistakes cluster in the same places.

1. **Back up the project.** Copy the whole project folder. Plugin problems are much easier to undo when you have a clean copy.
2. **Put the file in the right folder.** Drop the .js file into the project's js/plugins folder. The file name has to match the name the plugin expects, so don't rename it.
3. **Enable it in the Plugin Manager.** Open the Plugin Manager in the editor, add the plugin and switch it on. Fill in its parameters before you test.
4. **Mind the order.** Plugins that change the same windows or scenes can override each other. Put a plugin that other plugins depend on above them, and read the header notes of each one. Authors usually state when a plugin must sit above or below another.
5. **Set up one test shop.** Make a single merchant with two or three items, run a playtest, and open the shop. Check buying, selling, the cancel button, and what the shop looks like on a small window.
6. **Add rules or currencies gradually.** Add one condition or one currency at a time, and test after each. If something breaks, you know which change did it.
7. **Switch off other shop-related plugins while testing.** If the shop misbehaves, disable your other menu and window plugins one by one until it stops. The last one you switched off is your conflict.

The most common failure is a plugin that redraws the same window as your shop plugin. Layout, menu and message plugins are the usual suspects. Test those combinations early, before you've built forty shops on top of the setup.

When you buy from us, a shop plugin is meant to be dropped in and configured through its parameters, in line with our focus on modular plugins that don't ask you to write code. Read the plugin's description page for its specific parameters and notes.

## Text colors in shop item names

Players read a shop mostly through item names and descriptions, so color helps: a rare item in gold, a cursed one in red. RPG Maker's message and text system uses escape codes, small codes in the text that get expanded when the game draws it. As a [localization guide](https://runetranslate.com/blog/how-to-translate-rpg-maker-games) explains, \C[1] switches the text to palette color 1.

The default MV codes run 0 to 31 and read from the colors in the window skin image. That's enough for most games. If you want more, TSR's free [TextColorAddOn plugin for MV](https://the-northern-frog.itch.io/tsr-textcoloraddonjs) adds custom colors from code 32 up, defined by name, hex or rgba, plus two-color gradients and outline settings. Its page says the codes also work in database entries such as item, weapon and armor names, which is exactly where shop lists pull their text from. It also notes that load order matters: with some message plugins the add-on has to sit above them, and gradients may show only the second color with certain text effects. That's the same lesson as with shop plugins: test the combination.

If your game is for MZ, check that a color plugin lists MZ support on its page before you rely on it. The codes themselves are a good starting point for any item name you display in a shop.

## Picking by project type

Small hobby project, a few towns: use the built-in shop command and don't add anything. You'll finish faster.

![Project types mapped to shop plugin choices](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796542563044_Project-types-mapped-to-shop-plugin-choices.jpeg)

A campaign with factions, quests and shifting economies: choose Master Merchant Shops MZ. Rules written once beat copied event pages, especially when you revise your story halfway through.

A game with a special currency, cosmetic goods or a boutique: choose Cash Shop Core and keep gold for ordinary trade.

A classroom game, where an educator wants students to practice buying, budgeting or trading: a rule-based shop lets you vary the prices and stock for each lesson, and a second currency can model a different kind of resource. Our library also includes educational minigame packs, so the shop can sit alongside them.

A studio shipping commercially: our resources are described as whitelabel-ready for commercial use or resale, so look at the licensing notes on each listing page before you plan a release.

## Get the shop and the rest of the toolkit

If your design needs merchants that react to the story, start with [Master Merchant Shops MZ](https://rpg-maker-plugins.itch.io/master-merchant-shops/). If it needs a premium currency, take [Cash Shop Core](https://rpg-maker-plugins.itch.io/cash-shop-core/). The wider [RPG Maker Plugins library](https://rpg-maker-plugins.itch.io/) has over 900 downloadable plugins for MV and MZ, from minigames to music generators, and the [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) is 79.99 USD one-off.

[![REDLINE — Arcade-Racing BGM Generator for RPG Maker MZ & MV](https://media.ai-fast-cdn.com/blog-images/organization-61610/1796542586818_REDLINE-Arcade-Racing-BGM-Generator-for-RPG-Maker-MZ-MV-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/redline/)

## Our view on shops in RPG Maker

> We think a shop is one of the most under-designed parts of an RPG. Players visit it dozens of times, and it's where they feel the economy of your world. A merchant that never changes teaches them to stop looking.
>
> That's why we made shop plugins modular. You add the one capability you need, whether that's rules for a shopkeeper or a premium currency, and leave the rest of your project alone. Our whole library is built on that idea: over 900 plugins for MV and MZ that you can add without extensive coding.
>
> We also keep updating our plugins and answering questions from the people who use them. If you're stuck on a setup, that's what the community and our support are for.
>
> *RPG_Maker_Plugins*

## FAQ

### Can I use more than one shop plugin in the same MZ project?

Yes, as long as they don't try to redraw the same scene. Install them one at a time, test after each, and keep the plugin order documented. Our two shop plugins do different jobs, one for rule-based shopkeepers and one for a premium currency, so they're a natural pair.

### Do I need to know JavaScript to use a shop plugin?

No. Most of the work happens in the Plugin Manager parameters and in event commands. Our plugins are designed for modular use without extensive coding.

### Will an MV plugin work in MZ?

Not automatically. MV and MZ handle plugins differently, so check that the listing names the version you use. Our shop plugins are labeled for MZ.

### How do I color item names in a shop?

Put a color escape code such as \C[2] before the name in the database entry, and \C[0] after it to return to normal. Color codes in item names show in the shop list. A color add-on can give you more colors than the default 32.

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
