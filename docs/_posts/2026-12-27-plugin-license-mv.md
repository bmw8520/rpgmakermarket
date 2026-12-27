---
layout: post
title: "RPG Maker MV Plugin Licenses: What You Can Use, Edit and Sell"
date: 2026-12-27
description: "What an RPG Maker MV or MZ plugin license allows: commercial games, credit, edits, resale and missing terms, plus how to choose plugins that fit your project."
image: "https://media.ai-fast-cdn.com/blog-images/organization-61610/1798191485645_Sketch-framed-title-card-about-plugin-licenses.jpeg"
tags: ["plugin license mv"]
source: babylovegrowth
---
# RPG Maker MV Plugin Licenses: What You Can Use, Edit and Sell

![Sketch-framed title card about plugin licenses](https://media.ai-fast-cdn.com/blog-images/organization-61610/1798191485645_Sketch-framed-title-card-about-plugin-licenses.jpeg)

An RPG Maker MV or MZ plugin's license is set by whoever made the plugin, so owning the engine doesn't tell you whether you can sell a game that uses it. You need the author's terms for commercial use, credit, edits and sharing, and you want them settled before you build a quest system on top of that file. The smart move is to choose plugins that already match how you plan to ship. That's why our [RPG Maker MV and MZ catalog](https://rpg-maker-plugins.itch.io/) includes whitelabel-ready resources (material you can brand as your own) made for commercial use or resale.

## TL;DR

- A third-party plugin follows its author's terms. Official add-ons follow Gotcha Gotcha Games' add-on terms.
- "Free to download" and "free to use in a game you sell" are separate permissions.
- No license and no terms means you have no clear permission. Ask the author or use a different plugin.
- Editing a plugin for your own game and sharing that edited file are two different rights.
- Keep a simple license log for every plugin in your project, then build your credits screen from it.

## Table of Contents

- [Who Sets the Rules for an MV or MZ Plugin](#who-sets-the-rules-for-an-mv-or-mz-plugin)
- [Using Plugins in a Commercial Game](#using-plugins-in-a-commercial-game)
- [Editing, Sharing and Reselling Plugins](#editing-sharing-and-reselling-plugins)
- [Missing or Conflicting Terms](#missing-or-conflicting-terms)
- [A License Check for Your Project](#a-license-check-for-your-project)
- [Picking Plugins That Fit How You'll Ship](#picking-plugins-that-fit-how-youll-ship)
- [Our Take: Choose the License With the Feature](#our-take-choose-the-license-with-the-feature)
- [FAQ](#faq)
- [Sources](#sources)

## Who Sets the Rules for an MV or MZ Plugin

A plugin license is just the plugin's terms of use. The [official RPG Maker MZ plugin tutorial](https://rpgmakerofficial.com/product/mz/plugin/make/sozai.html) explains that authors can write their own terms, and it recommends adopting a widely known license so questions like commercial use and adult content have clear answers. The same logic applies to the MV plugin you dropped into your `js/plugins` folder last night.

Three different agreements can touch one project, and mixing them up is where people go wrong. Gotcha Gotcha Games (GGG), the company behind RPG Maker, publishes [product terms that separate them](https://www.rpgmakerofficial.com/en/support/rule/). Third-party add-ons are subject to their developers' own terms. GGG says it won't claim restrictions on them unless GGG or its products suffer damage. Official add-ons, the plugins GGG itself provides, have their own add-on terms.

| What you're using | Whose terms apply | What to look for |
|---|---|---|
| The RPG Maker engine and its materials | GGG | Game distribution rules and required notices |
| Official add-ons | GGG's add-on terms | Where and how you can distribute them |
| Third-party plugins, free or paid | The plugin's author | Commercial use, credit, edits, sharing |

So "I bought MV" covers the first row. It does nothing for the third.

### Where to find a plugin's terms

Look in three places. Start with the page you downloaded it from, including any linked terms page. Then open the `.js` file in a text editor and read the comment block at the top, along with the help text you see in Plugin Manager. Finally, check the download for a ReadMe or LICENSE file.

Save a copy of whatever you find, with the date. Pages get redesigned, authors move, and two years from now you won't remember which version of the terms you agreed to. A screenshot in a `licenses` folder inside your project takes half a minute.

## Using Plugins in a Commercial Game

You can sell a game built with plugins when each plugin's terms allow commercial use. Read for that exact permission. "Free plugin" describes the price of the download, and a pay-what-you-want file you grabbed for $0 still comes with whatever conditions its author set.

Commercial terms tend to differ on a few points, so check each one:

1. Whether paid games are allowed at all, and whether they need a separate purchase or permission.
2. Whether the permission covers one game or every game you make.
3. Whether you must credit the author, and in what wording.
4. Whether there are content limits, such as on adult games.
5. Whether ads, in-app purchases or crowdfunding count as commercial use.

That last one catches hobbyists. Your free web game with a tip jar might count as commercial under one author's wording and not under another's. If the terms don't say, ask before you turn the tip jar on.

### Credits and notices

Plugin credit and engine notices are separate lines on your credits screen. For MZ, the [user license agreement in the official help](https://rpgmakerofficial.com/product/MZ_help-en/02.html) asks you to state that the game was made with the software and to display the notation "©Gotcha Gotcha Games Inc./YOJI OJIMA 2020". MV's agreement has [its own user notification rules](https://old.rpgmakerweb.com/support/information/eula) for distributed games, so copy the wording for the engine you actually ship with.

For plugins, use the author's requested name, spelled their way. Credit them even when it's optional. It costs you one line, and it makes your own records much easier to audit.

### Schools and studios

If you're a teacher or a small company, check the engine side too. GGG's [product terms](https://www.rpgmakerofficial.com/en/support/rule/), updated June 22, 2026, apply to personal use (commercial use included) and call for individually negotiated terms for organizations. Sort that out with GGG before a class set or a studio rollout. Then read each plugin's terms for how many people or machines a purchase covers, since one teacher's download isn't automatically thirty students' download.

## Editing, Sharing and Reselling Plugins

This is the part people get wrong most often, because "I can use it" feels like "I can do what I like with it". Treat these as four separate questions: can you run it in your game, can you edit it, can you pass the file to someone else, and can you sell it as part of a resource pack?

Official add-ons have a clear answer. Under [GGG's add-on terms](https://www.rpgmakerofficial.com/en/support/rule/), you can modify them for your own games and distribute them together with a game made using GGG products. You can't distribute them on their own, edited or not.

Third-party plugins depend on the license. These are the common patterns:

- The MIT License is short and permissive. It [allows commercial use, modification and distribution](https://choosealicense.com/licenses/), as long as you keep the copyright and license notices.
- GPL licenses also allow commercial use, but they come with [bigger obligations when you distribute](https://choosealicense.com/licenses/), including making source code available and keeping the same license. Read these carefully before putting GPL code into a game you plan to sell.
- Custom terms often allow edits for your own game while banning reposts of the edited file. Read the exact wording.
- A "no derivatives" condition means you shouldn't be sharing altered versions.

With MIT, the notice is the whole job. Leave the comment block in the `.js` file alone, even if you strip out features or run the file through a minifier, and add the license text to your credits or a text file shipped with the game.

### Porting an MV plugin to MZ

Porting is editing. If you've got an MV plugin you love and your new project is in MZ, the author's terms decide whether you can adapt it, and the converted file keeps the original license and credit. When the terms allow it, our [MV-2-MZ Migrator](https://rpg-maker-plugins.itch.io/mv-2-mz-migrator/) is built to run and convert MV plugins in RPG Maker MZ. Going the other direction, there's our [MZ-2-MV Migrator](https://rpg-maker-plugins.itch.io/mz-2-mv-migrator/) for converting MZ plugins. Keep the original header in place, add a line noting what you changed and when, and don't repost the converted copy unless the license lets you share modified versions.

[![MV-2-MZ Migrator \| Run & Convert MV Plugins in RPG Maker MZ](https://media.ai-fast-cdn.com/blog-images/organization-61610/1798191369542_mv-2-mz-migrator-run-convert-mv-plugins-in-rpg-maker-mz.png)](https://rpg-maker-plugins.itch.io/mv-2-mz-migrator/)

### Reselling and whitelabel

Selling a finished game and selling the plugin itself are very different permissions. If you want to bundle tools into an asset pack, deliver them to clients as your own, or build a resource kit for resale, you need terms that say so. That's what whitelabel licensing is for. Permission to "use commercially" alone usually speaks to your game, so don't stretch it to cover a resale pack.

## Missing or Conflicting Terms

You find a perfect old plugin on a forum mirror. No header, no ReadMe, author unknown. It's tempting, especially at 1 a.m. with a demo due.

Don't ship it. The [official plugin tutorial](https://rpgmakerofficial.com/product/mz/plugin/make/sozai.html) warns that when a plugin has no license or terms at all, simply using it may infringe copyright. Silence isn't permission.

Work through it in this order. First, trace the original release, because a repost may have dropped the header or the terms page. Next, contact the author and ask a specific question: "Can I use this in a paid game on itch.io and Steam, edit it, and credit you as X?" Keep the reply. If you get no answer, remove the plugin and replace the feature with one whose permissions you know.

![Three steps for resolving uncertain plugin permissions](https://media.ai-fast-cdn.com/blog-images/organization-61610/1798191512693_Three-steps-for-resolving-uncertain-plugin-permissions.jpeg)

Conflicts happen too. The download page says "free for commercial use" while the file header says "non-commercial only". Don't pick the version you like better. Ask the author which one is current, and hold the release of that feature until you know. If the answer is no, you'd much rather learn that during development than after your launch page is live.

## A License Check for Your Project

Here's a made-up example. You're about to sell a small MV game for $9.99, and it uses four plugins. You open a spreadsheet and fill in one row each.

| Plugin | Terms found | Paid game? | Action |
|---|---|---|---|
| Menu tweak | MIT, in the file header | Yes | Keep the notices, add credit |
| Lighting effect | Free for hobby use, paid license for commercial | Only after purchase | Buy the license, save the receipt |
| Official add-on | GGG add-on terms | Yes, shipped inside the game | Don't share the file on its own |
| Fishing minigame | Nothing anywhere | No clear permission | Ask the author or replace it |

Ten minutes of work, and you've found the one plugin that could have caused real trouble. Add columns for the source link, the version, the date you saved the terms and the exact credit line. Your credits screen then writes itself.

Run the check at three moments: when you add a plugin, when you update it (terms can change between versions) and before you publish. Adding it to your log on day one is far easier than reconstructing forty downloads the week before release.

For team projects, keep the log where everyone can see it. One person should be allowed to say "that doesn't go in the build yet". In a classroom, have students fill in their own rows. It's a quick, practical lesson in creators' rights, using files they actually care about.

### License keys and second-hand licenses

Some paid plugins ask for a serial or key, usually entered in Plugin Manager. Follow the seller's activation terms, keep your receipt and key together, and don't assume a license moves along with a file. A friend handing you their copy, or offering to sell you the license they no longer use, only works if the terms allow transfer.

## Picking Plugins That Fit How You'll Ship

Start from your release plan, then pick features. A free jam game, a paid Steam release, a classroom project and a resource pack for resale each need different permissions, and it's much easier to filter at the start than to swap systems later.

Our shop has more than 900 downloadable plugins and assets for MV and MZ developers, from minigames to sound generators, designed to be added one module at a time without heavy coding. You'll find animated travel scenes, history and STEM minigames, background music generators, tilesheets and sprite bundles.

[![MZ-2-MV Migrator | MZ Plugin Converter](https://media.ai-fast-cdn.com/blog-images/organization-61610/1798191661074_MZ-2-MV-Migrator-MZ-Plugin-Converter-and-2-more-products.jpeg)](https://rpg-maker-plugins.itch.io/mz-2-mv-migrator/)

Building something you'll sell or rebrand? Start with the whitelabel-ready resources in the [RPG Maker plugin and asset collection](https://rpg-maker-plugins.itch.io). We also offer a one-time [Lifetime Supporter Pass at $79.99](https://rpg-maker-plugins.itch.io/lifetime-supporter-pass/), and the pass page sets out the details.

## Our Take: Choose the License With the Feature

> We think licensing belongs in your design notes, right next to the battle system and the map list. A feature isn't ready for your game until you know you can ship it.
>
> That's why we build around modular pieces for MV and MZ. You can add the minigame, travel scene or sound tool you need, see how it plays, and keep your project organized plugin by plugin. We also offer whitelabel licensing, because plenty of creators want to do more than release one game: they want to make client work, classroom kits or resource bundles of their own.
>
> Our advice is to decide early which of those you are. If resale or rebranding is anywhere in your plans, go whitelabel from the start. And keep that license log, even for a weekend project. Weekend projects have a funny way of turning into real releases.
>
> We back our library with ongoing updates and customer support, so you can spend your evenings on the fun part: building the world.
>
> *RPG_Maker_Plugins*

## FAQ

### Do RPG Maker MZ plugin licenses work the same way as MV ones?

Yes, the principle is the same: a third-party plugin follows its author's terms in either engine. Check the terms for the specific file, since an author may treat MV and MZ versions differently. The engine notices you display should match the engine you ship with.

### Do I have to credit a plugin author in my game?

You do if the license or terms require it, and the MIT License requires you to keep its copyright and license notices. When credit is optional, we'd still include it. A clear credits list also helps you prove where each feature came from.

### Can I share a plugin with my teammate or students?

Only as far as its terms allow. An open license such as MIT permits distribution with its notices kept, while a paid or custom license may limit use to the buyer. For a team or class, look for wording about seats or users before you copy the file around.

### Can I sell a plugin I've edited?

Only when the original license allows both modification and redistribution, and you meet its conditions. Editing a file doesn't make the original code yours. Official add-ons can't be distributed on their own, even after you've modified them.

## Sources

- [RPG Maker MZ plugin tutorial: publishing your plugin as material](https://rpgmakerofficial.com/product/mz/plugin/make/sozai.html)
- [RPG Maker Official: rules and product terms](https://www.rpgmakerofficial.com/en/support/rule/)
- [RPG Maker MZ user license agreement](https://rpgmakerofficial.com/product/MZ_help-en/02.html)
- [RPG Maker MV EULA](https://old.rpgmakerweb.com/support/information/eula)
- [Choose a License: license list and conditions](https://choosealicense.com/licenses/)

Disclaimer: This article is for informational purposes only. The author is not affiliated with the creators of RPG Maker or the plugins discussed. All plugin names, trademarks, and links belong to their respective owners. The author may include links to external projects or repositories. Readers should review each project’s license and documentation before downloading or using any plugin.
