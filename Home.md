# Shop Search AddOn for QuickShop

An unofficial add-on for [QuickShop-Hikari](https://www.spigotmc.org/resources/100125/) that gives your players an in-game `/finditem` command to search every shop on the server at once, instead of walking around hoping to spot the right sign.

![ModrinthAvailableFor](https://img.shields.io/badge/dynamic/json?label=Minecraft%20Java%20Edition:&color=4bab62&query=version&url=https://api.blueish.dev/api/minecraft/version?id=asp13ugE)
![Ver](https://img.shields.io/spiget/version/95104?label=Latest%20Spigot%20Version)
![Build Status](https://github.com/myzticbean/QSFindItemAddOn/actions/workflows/maven.yml/badge.svg?branch=master)

## Wiki pages

- **[Commands](Commands)**: everything players and admins can run
- **[Permissions](Permissions)**: the full permission node list and defaults
- **[Sample config.yml](Sample-config.yml)**: an annotated copy of the config with every option explained

## What it does

Players type `/finditem`, and a menu opens where they can search for an item by name or type. The plugin scans every shop on the server, both buying and selling, and shows the results in a paginated GUI with prices, stock, owner, location, and (optionally) a warp or teleport button to get there.

## Getting started

1. Make sure [QuickShop-Hikari](https://www.spigotmc.org/resources/100125/) and [Vault](https://www.spigotmc.org/resources/34315/) (with an economy plugin) are installed.
2. Drop the plugin jar into your server's `plugins` folder.
3. Restart the server. A `config.yml` will be generated automatically.
4. In game, run `/finditem` to try it out.

That's it, no extra setup is required to get the basic search working. See [Sample config.yml](Sample-config.yml) for the optional tuning.

## Features

**Search**
- Search by item type or by a free-text query, with tab completion
- Matches custom items by their custom model data instead of just the base material
- Enchantments and potion effects (including custom colors) are shown right in the results
- Enchant glow is hidden automatically if the item has the "hide enchants" flag
- Out-of-stock shops are skipped by default so players don't waste a trip
- Optionally limit results to a distance from the player (`shop-search-max-distance` in `config.yml`), handy on large servers where a shop three continents away isn't useful
- Optionally restrict searches to already-loaded chunks for lower server load

**Shop privacy**
- Shop owners can hide their own shop from search results with `/finditem hideshop`, and unhide it with `/finditem revealshop`

**Getting to the shop**
- Safe direct teleportation to a shop, with an optional delay and a check that the landing spot isn't going to hurt the player (both are configurable, and both can be bypassed with permissions if you want staff to skip them)
- Or teleport players to the nearest warp instead, using PlayerWarps or EssentialsX warps
- Run your own custom commands when a player clicks a search result, useful if you use a different teleport or warp plugin

**Customization**
- Every message in `config.yml` supports hex color codes
- Command aliases, GUI titles, button materials, and lore text are all editable in `config.yml`
- Large prices can be shortened automatically (for example, `$10,210,100` shown as `$10.21M`)
- Optional shop visit counter you can show in the GUI lore with the `{SHOP_VISITS}` placeholder

**Server control**
- Block specific worlds from appearing in search results
- Block specific materials from being searchable at all (useful for blocking things like command blocks or barriers that shouldn't be shop items in the first place)
- Works on both Paper and Folia servers

## Integrations

The plugin picks these up automatically if they're installed, no extra configuration needed beyond what's in `config.yml`:

- **[PlayerWarps](https://www.spigotmc.org/resources/66692/)**: shows the nearest warp to each shop in the search results
- **EssentialsX Warps**: same idea, using Essentials warps instead. The warp list refreshes every 15 minutes in the background to keep searches fast. If you just added a warp and don't want to wait, run `/finditemadmin reload`
- **WorldGuard**: can show which region a shop is in (if regions overlap, the highest priority one is used)
- **Residence**: can show which residence (including subzones) a shop is in
- **BentoBox**: shops on locked islands are excluded from search results

None of these are required. The plugin works fine with just QuickShop-Hikari and Vault installed.

## Requirements

- [QuickShop-Hikari](https://www.spigotmc.org/resources/100125/) v6.3.0.0 or higher
- [Vault](https://www.spigotmc.org/resources/34315/) with a compatible economy plugin
- Paper 1.20 or higher (Folia is supported too)

**Note:** support for the older QuickShop Reremake fork has been dropped completely. If you're still on Reremake, this plugin won't work for you.

## Issue tracking

Please create a new issue [here](https://github.com/myzticbean/QSFindItemAddOn/issues) if you encounter any errors. Please explain your issue in detail and attach your console log if possible. That same page also lists what's currently being worked on.

## How to contribute?

See more details [here](https://github.com/myzticbean/QSFindItemAddOn/blob/master/CONTRIBUTING.md).

## BStats Metrics

[![BigImage](https://bstats.org/signatures/bukkit/QSFindItemAddOn.svg)](https://bstats.org/plugin/bukkit/QSFindItemAddOn/12382)

## Demo

### How to use `/finditem`?
![/finditem_usage](https://cdn.modrinth.com/data/asp13ugE/images/bb37966809c9d7ab3201988ef58b2060688584f3.png)
![alt text](https://cdn.modrinth.com/data/asp13ugE/images/878e9b703343a65c963d790d875ad5dbe6ac309d.png)
### Multiple search result pages:
![alt text](https://cdn.modrinth.com/data/asp13ugE/images/33cb7d96cabb709bc630685c9e6fdc1b9cd7b3bb.png)
### Shows item enchantments:
![alt text](https://cdn.modrinth.com/data/asp13ugE/images/8ac5643bc042b897e549400e29186d87024b3a71.png)
### Shows Potion colors and effects:
![alt text](https://cdn.modrinth.com/data/asp13ugE/images/786ce10d42c5e92cbbd12b7f1ee81011796acbe0.png)
### Shows custom item names and lore:
![alt text](https://cdn.modrinth.com/data/asp13ugE/images/0c30b767bfc9df1f4a79afef677c0fc262fa62c5.png)
