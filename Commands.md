## Player commands

| Command | Description |
| ------- | ----------- |
| `/finditem TO_SELL {item type \| item name}` | Find shops that are selling this item (so you know where to buy it) |
| `/finditem TO_BUY {item type \| item name}` | Find shops that are buying this item (so you know where to sell it) |
| `/finditem TO_SELL *` / `/finditem TO_BUY *` | Browse every shop on the server |
| `/finditem hideshop` | Run this command while looking at the shop (not the shop sign) you wish to hide, and it will no longer appear in searches |
| `/finditem revealshop` | Run this command while looking at a hidden shop to make it public again |
| `/finditem` | Shows the full command list in game |

The `TO_SELL` / `TO_BUY` labels describe what the *shop* does, same as QuickShop itself, not what the searching player wants to do. If that wording is confusing for your players, you can rename these sub-commands in `config.yml` under `find-item-command.to-buy-autocomplete` and `to-sell-autocomplete`.

By default, `/finditem` also works as `/searchshop`, `/shopsearch`, and `/searchitem`. These aliases are configurable (or can be removed entirely) via `find-item-command.command-alias` in `config.yml`.

## Admin commands

`/finditemadmin` (alias `/fiadmin`) is for server staff:

| Command | Description |
| ------- | ----------- |
| `/finditemadmin reload` | Reloads `config.yml` without restarting the server |
| `/finditemadmin debug-mode {enable \| disable}` | Turns on/off extra console logging for troubleshooting |

See [Permissions](Permissions) for which permission node each command requires.
