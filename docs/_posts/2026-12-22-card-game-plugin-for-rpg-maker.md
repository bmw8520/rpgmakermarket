---
layout: post
title: "Card Game Plugin for RPG Maker: MV and MZ Options Compared"
date: 2026-12-22
description: "Compare card game plugins for RPG Maker MV and MZ: deckbuilder combat, collectible card battlers, eventing and mini-game add-ons, with prices and how to choose."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1797784270431_Hand-drawn-card-game-title-card-illustration.jpeg"
tags: ["card game plugin for rpg maker"]
source: babylovegrowth
---
# Card Game Plugin for RPG Maker: MV and MZ Options Compared

![Hand-drawn card game title card illustration](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797784270431_Hand-drawn-card-game-title-card-illustration.jpeg)

If you want cards in an RPG Maker game, the real choice is between three things: a deckbuilder that replaces your battle system, a collectible card battler you build content for, or a small card mini-game dropped into an otherwise normal JRPG. Each one needs a different plugin, and picking the wrong kind costs you weeks. This guide sorts the main options for MV and MZ, gives their listed prices, and shows where our own board, casino and gacha plugins fit when cards are part of a bigger game.

## TL;DR

- Want every fight to be a card duel? Card Game Combat by MythAtelier turns an actor's skill list into a deck, for MV and MZ.
- Want a Hearthstone-style collectible battler for MZ? ED5 Card Game Maker is built for that.
- Want a FF8-style card side game? Look at Irina's older MV card plugins, or event a simple game yourself.
- Cards aren't the whole game? Our [Board Game Engine](https://rpg-maker-plugins.itch.io/boardgame-core-mz/) and [Gacha System](https://rpg-maker-plugins.itch.io/gacha-system-mz/) for MZ cover the table-game and pack-opening side.

## Table of Contents

- [Decide what kind of card game you're making](#decide-what-kind-of-card-game-youre-making)
- [The main card game plugins for RPG Maker](#the-main-card-game-plugins-for-rpg-maker)
- [Side-by-side comparison](#side-by-side-comparison)
- [What to check before you buy](#what-to-check-before-you-buy)
- [Where our plugins fit when cards are part of a bigger game](#where-our-plugins-fit-when-cards-are-part-of-a-bigger-game)
- [Which one should you pick?](#which-one-should-you-pick)
- [FAQ](#faq)
- [Sources](#sources)

## Decide what kind of card game you're making

Most searches for this keyword blur three very different projects.

The first is **card combat**. Your party fights with hands of cards instead of a command menu. This replaces the battle system, so it touches your skills, enemies, balance and UI. It's the biggest commitment and the most distinctive result.

The second is a **collectible card battler**: decks, packs, card stats, a playing field. Your RPG might have a card tournament, or the whole game might be one. You'll author a lot of card data.

The third is a **card mini-game**: a side activity in a tavern, a rival you challenge in a town. The player expects it to be quick, and you don't want it to rewrite your battle engine.

Write down which of the three you're building before you open a store page. A deckbuilder plugin is overkill for a tavern game, and a tavern mini-game script won't give you roguelike deckbuilding.

![Three card game types for RPG projects](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797784345948_Three-card-game-types-for-RPG-projects.jpeg)

## The main card game plugins for RPG Maker

These are the ones that show up again and again in search results and forum threads. Prices are the ones each seller listed when I checked in late 2026, and sellers change them and run sales, so confirm on the store page.

### Card Game Combat (MythAtelier), MV and MZ

This is the most complete option for deckbuilder combat. It's a suite of plugins that converts an actor's skill list into a deck of cards, so each battle becomes a deckbuilding duel. It runs on both MV and MZ, it has a public documentation wiki covering parameters, plugin commands, notetags, actions and passives, and it also appears as a [Steam](https://store.steampowered.com/app/3243580/RPG_Maker_MZ_Card_Game_Combat_Deckbuilder_Engine/) listing for MZ.

The itch.io page lists the main plugin at $25.00 and a bundle of six items, with the main plugin and its expansions, at $50.00. Downloads include demo projects and blank templates, which is where you'd start if you've never set up a deckbuilder before. Because skills are the card source, the learning curve is mostly notetags: every skill you already have can become a card, and you tune cost, effects and rarity from there.

Pick this when cards are the game. Skip it for a side activity, because it changes how every battle works.

### ED5 Card Game Maker (ChigooX), MZ

ED5 is a collectible card battler engine for MZ in the style of Hearthstone. Its trailer describes cards, decks and packs as forms inside the Plugin Manager, which suits people who'd rather fill in fields than write script calls. The itch.io page lists it at a minimum of $14.99, and also sells it inside a 43-item plugin bundle at $99.99.

This is the better fit when you want collectible cards, opening packs and building decks, rather than skills-as-cards. It's newer than the others here and MZ-only, so MV projects should look elsewhere.

### Irina's card plugins, mostly MV

The older route is the Collectible Card Game plugin from Atelier Irina and the related Card Game Mechanics plugin, which a community wiki describes as an MV plugin usable in free or commercial games. These show up in forum threads from people who want a card mini-game in the style of the FF8 or FF9 side games. Reddit threads asking whether anyone has really used them are a reminder that it's an older plugin with a thinner support trail, so budget some time to read the docs and test on a copy of your project.

It's a reasonable choice for an MV game that needs a card side game and not a battle overhaul.

### Eventing it yourself

You don't always need a plugin. The official RPG Maker blog has a tutorial showing [how to event a card game in MZ](https://www.rpgmakerweb.com/blog/card-game-eventing-flipping-cards-drawing-a-hand): flipping cards with picture animations, drawing unique five-card hands from variable arrays and showing the player's and dealer's hands together. That covers a simple blackjack or high-card game. It gets painful when you want deck management, card effects or an AI opponent, and that's the point where a plugin saves you more time than it costs.

## Side-by-side comparison

| Option | Best for | Engine | Listed price | Learning curve |
|---|---|---|---|---|
| Card Game Combat | Deckbuilder battles | MV and MZ | $25.00, bundle of 6 at $50.00 | Medium: notetags, demo projects and wiki help |
| ED5 Card Game Maker | Collectible card battler | MZ | From $14.99, or $99.99 in a 43-item bundle | Medium: Plugin Manager forms |
| Irina's card plugins | Card side game in the older style | Mostly MV | Check the store page | Medium to high: older docs |
| Eventing | Simple hand-drawing games | MV and MZ | Free with your engine | High effort, low power |

The engine column matters more than people expect. MV runs on JavaScript with PIXI and was last updated years ago, and MZ is the newer engine, so most recent plugins target MZ first. Check the plugin's stated engine before you pay, and if your project is MV with a lot of other plugins, test the card plugin in a copy.

## What to check before you buy

A short list saves you from most regrets.

Start with **plugin order and conflicts**. Battle-system plugins, especially ones that replace the command window, are sensitive to load order. Put the card plugin near the battle plugins and test every other battle plugin you use.

Then read the **license**. Most itch.io plugins allow commercial games, but the terms differ on credit, on redistributing the plugin files, and on whether you can resell assets. Read the terms on the product page for the exact plugin and keep a copy of the purchase receipt with your project files.

Look for **demo projects**. A plugin that ships with a working sample game lets you see how cards, costs and decks are wired before you touch your own data. This is the single best predictor of whether you'll finish setting it up.

Last, count your **card art needs**. Whichever plugin you choose, the plugin is a few hundred kilobytes and the art is the real work. A collectible game with 100 cards needs 100 illustrations, frames and icons. Plan for that before you plan the rules.

## Where our plugins fit when cards are part of a bigger game

We don't sell a deckbuilder plugin, and we'd rather say so than stretch the truth. What our library covers is the stuff around the cards that makes a card game feel like part of an RPG world.

The [Board Game Engine](https://rpg-maker-plugins.itch.io/boardgame-core-mz/) for MZ brings chess, battleship and checkers inspired play into your game, which works well beside a card game when your tavern or inn has several table games. [The Casino Corner](https://rpg-maker-plugins.itch.io/the-casino-corner/) gathers its plugins on one page, so you can look through what's included before picking. And the [Gacha System](https://rpg-maker-plugins.itch.io/gacha-system-mz/), a lottery and loot plugin for MZ, gives you a ready-made way to hand out rewards, which suits pack-opening loops where the player pulls new items after a win.

A typical combination: use a card plugin for the cards themselves, a gacha or lottery plugin to reward the player with new draws, and a board game as a second minigame in the same inn. Every plugin we sell is built around modularity, so you can add one capability without rewriting the rest of your project.

If you expect to keep adding plugins, the [Lifetime Supporter Pass](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/) is listed at $79.99, one-off. You can see the full range of MV and MZ plugins, minigames, music generators and asset bundles on the [RPG Maker Plugins store](https://rpg-maker-plugins.itch.io/).

[![Board Game Engine — Chess, Battleship, Checkers  & More-Inspired for RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797784441607_Board-Game-Engine-Chess-Battleship-Checkers-More-Inspired-for-RPG-Maker-MZ-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/boardgame-core-mz/)

## Which one should you pick?

Here's the verdict I'd give across a desk.

If you're on MZ and the card duel is the core of the game, buy Card Game Combat and start from its demo project. The bundle makes sense once you know you want the expansions, because six items for $50.00 beats buying them one at a time.

If your idea is a collectible battler with packs and decks, and you're on MZ, try ED5. At $14.99 as the entry point it's the cheapest way into that genre.

If you're on MV and only need a side game, look at Irina's plugins, or event a basic game using the official tutorial. Don't pull a battle-system replacement into a project that's mostly done.

![Which one should you pick?](https://media.ai-fast-cdn.com/blog-images/organization-61610/1797784309275_Which-one-should-you-pick-.jpeg)

If you're an educator building a class activity, eventing a matching or memory game is a sensible start, since the rules are simple and you control the content. When you want the game to look more finished, add a board game or lottery plugin from our library.

One rule applies to every case: build a tiny playable version first. One enemy, ten cards, one win condition. If that's fun, scale up.

> ## Our view on cards in RPG Maker
>
> Most developers who ask about card plugins really want a change of pace in their game. A card duel, a tavern table, a reward draw: each of these breaks up the usual loop of walking, talking and fighting.
>
> That's why we build our library as modular pieces. A board game engine, a gacha system and a casino collection each add one thing and plug in without extensive coding. You don't have to commit your whole project to one big system to get variety, and that's what lets hobbyists, educators and small studios ship playable games sooner.
>
> Pair a dedicated card plugin with these and you've got a game that feels designed, not assembled. Start small, ship a playable slice, then add the next piece.
>
> *RPG_Maker_Plugins*

## FAQ

### Can I make a card game in RPG Maker without a plugin?

Yes, for simple games. The official RPG Maker blog shows how to flip cards, draw hands and handle a dealer using events and variables in MZ. Anything with deck building, effects or an AI opponent gets complicated quickly, and a plugin is the better route.

### Does Card Game Combat work in both MV and MZ?

Its store page describes it as a plugin for both MV and MZ. Use the demo projects and blank templates that come with it to check how it behaves with your other battle plugins before you build a full game.

### Can I sell a game that uses a card game plugin?

Usually yes, but each plugin has its own terms of use. Read the license on the product page, note any credit requirement, and check whether you can share the plugin files. Keep your receipt with the project.

### Which is the best card plugin for a beginner?

A plugin that ships with a demo project is the easiest to learn from. Card Game Combat includes demo projects and templates. ED5 uses Plugin Manager forms for cards, decks and packs, which suits people who prefer filling in fields over notetags.

## Sources

- [Card Game Eventing: Flipping Cards and Drawing a Hand (RPG Maker official blog)](https://www.rpgmakerweb.com/blog/card-game-eventing-flipping-cards-drawing-a-hand)
- [RPG Maker MZ - Card Game Combat Deckbuilder Engine (Steam)](https://store.steampowered.com/app/3243580/RPG_Maker_MZ_Card_Game_Combat_Deckbuilder_Engine/)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
