TotalFreedomMod uses a rank-based permissions system, as opposed to traditional Bukkit [permission nodes](https://docs.papermc.io/paper/dev/how-do-plugins-work/#permissions). Commands check the player's rank against a minimum required rank.

The plugin discerns between three types of rank: Player, Admin (a player added to `/saconfig`) and Console (an admin using the console).  Player ranks are determined automatically when a player joins the server (or after a player is manually opped) whereas Admin ranks are assigned manually through the admin list and verified by IP address.

### Rank hierarchy (lowest to highest)
| Rank | Type | Tag | Description |
| -------- | ------- | ------- | ------- |
| `IMPOSTOR` | Player | `[Imp]` | An *Impostor* is a Player impersonating an Admin.
| `NON_OP` | Player | - | A Player who has not been opped. |
|`OP` | Player | `[OP]` | A Player who has been opped (regular state). |
| `SUPER_ADMIN` | Admin | `[SA]` | Super Admin |
| `TELNET_ADMIN` | Admin | `[STA]` | Telnet Admin |
| `SENIOR_ADMIN` | Admin | `[SrA]` | Senior Admin |
| `TELNET_CONSOLE` | Console | `[Console]` | A Telnet Admin using the console. |
| `SENIOR_CONSOLE` | Console | `[Console]` | A Senior Admin using the console. |

The `IMPOSTOR` rank is a special case because it is applied by the plugin to any player who joins using an admin's username from an unregistered IP (and only if the server is operating in cracked mode).

There are two "titles," which appear as ranks: Developer (`[Dev]`), which applies to the list of plugin developers that is hardcoded in the plugin, and Owner (`[Owner]`), which applies to players listed as owners in the `config.yml`.

### Admin list
Admins are stored in `admins.yml`.  Each admin entry contains:
```yaml
prozza:
  username: Prozza
  active: true
  rank: SENIOR_ADMIN
  ips:
    - 192.168.1.100
    - 10.0.0.50
  last_login: Wed, 2 Apr 2016 16:08:39 +0200
  login_message: 'the &5Lead Developer&b!'
```
Fields should be self-explanatory.  The `ips` is a list of IP addresses this admin can login from, and `last_login` is used to remember when an admin last logged in.  Admins can use `/myadmin setlogin <message>` to update the `login_message` (supports `&` color coding).

### Rank determination
When a player joins the server or runs a command, the plugin checks for their rank in the following order:

1. If the server is cracked, a player is using an admin's username and without a registered IP, the player is marked as an Impostor and frozen.
2. If the player's name or IP address matches an entry in `admins.yml`, the player is assigned their Admin rank.
3. If the player is opped, they are given the `OP` rank.  If not, they are given the `NON_OP` rank.