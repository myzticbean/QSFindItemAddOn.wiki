| Permission | Description | Default |
| ---------- | ----------- | ------- |
| `finditem.use` | Enables players to use the `/finditem` command | All players |
| `finditem.hideshop` | Enables players to use `/finditem hideshop` and `/finditem revealshop` | All players |
| `finditem.reload` | Enables use of `/finditemadmin reload` to reload the config | OP |
| `finditem.admin` | Enables use of all admin commands | OP |
| `finditem.shoptp` | If `tp-player-directly-to-shop` is enabled in config, players need this permission to teleport to a shop | OP |
| `finditem.shoptp.own` | Allows teleporting to your own shops | All players |
| `finditem.shoptp-delay.bypass` | Bypasses the configured teleport delay | OP |
| `finditem.shoptp.bypass-safetycheck` | Bypasses the safe-landing-spot check when teleporting to a shop | None |

For permissions set to **All Players** by default, negate the permission from a group using whichever permission management plugin you use if you want to restrict it.
For permissions set to **None** by default, you need to explicitly grant that permission for it to work.

See [Commands](Commands) for what each of these unlocks.
