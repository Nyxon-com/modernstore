![modernstore: a shop that restocks itself from weighted pools](.github/banner.jpg)

# ModernStore

**[Rotate the shop in your browser](https://nyxon-dun.vercel.app/minecraft#store)**, no download needed.

A rotating shop for Paper. On each cycle it draws items from a pool by weight. Version 1.1.4.

Requires Paper 26.2 and Java 25. CoinsEngine and PlaceholderAPI handle prices and balance. MMOItems and ItemsAdder are optional.

Data folder: `plugins/ModernStore/`.

## Install

1. Put `modernstore-1.1.4.jar` in `plugins/`.
2. Start the server. It creates `config.yml`, `gui.yml`, `confirmation.yml`, and `pools/`.
3. After a change: `/ns admin reload`. To test a rotation right away: `/ns admin forcerotate`.

Purchases take the balance with `<currency> take <player> <price>`. The balance is read through PlaceholderAPI. `currency` in `config.yml` is the CoinsEngine default, and each item can override it.

## Commands

| Command | What it does |
|---|---|
| `/ns`, `/ns open` | Opens the default pool |
| `/ns open [pool]` | Opens a pool |
| `/ns open <pool> <player>` | Opens it for another player |
| `/ns admin edit [pool]` | In-game editor |
| `/ns admin reload` | Reloads the files |
| `/ns admin forcerotate [pool]` | Rotates now |

Permissions:

| Node | Default | What it does |
|---|---|---|
| `nyxonstore.open` | everyone | Open the shop |
| `nyxonstore.vip` | op | See and buy VIP items |
| `nyxonstore.admin` | op | Editor, reload, forcerotate, and sees hidden and VIP items |

## config.yml

Timer, currency, broadcast, sounds, and shared icons (hidden, VIP, sold out).

```yaml
prefix: "<gray>[<gold>ModernStore</gold>]</gray>"
rotation: "1d 0h 0m"          # d / h / m, e.g. "12h 30m"
currency: "gold"              # CoinsEngine id, global default
default-pool: "default"

broadcast:
  enabled: true
  rotation: true
  warnings: true

hidden-item:
  material: "BARRIER"
  texture: ""
  owner: ""
  name: "<gray>Secret item</gray>"
  lore:
    - "<dark_gray>???"

vip-item:
  material: "BARRIER"
  name: "<gold>VIP item</gold>"
  lore:
    - "<gray>Unlock this with <gold>VIP</gold>"

sold-out-item:
  material: "BARRIER"
  name: "<red>Sold out</red>"
  lore:
    - "<gray>This item is sold out"

sounds:
  gui-open:      { sound: "BLOCK_CHEST_OPEN",             volume: 1.0, pitch: 1.0 }
  purchase:      { sound: "ENTITY_PLAYER_LEVELUP",        volume: 1.0, pitch: 1.0 }
  force-rotate:  { sound: "BLOCK_NOTE_BLOCK_PLING",       volume: 1.0, pitch: 1.0 }
  hidden-reveal: { sound: "ENTITY_EXPERIENCE_ORB_PICKUP", volume: 1.0, pitch: 1.2 }
```

For a head: `material: "PLAYER_HEAD"` and `texture` (base64, the Value field) or `owner` (a player's skin). `texture` and `owner` only work with `PLAYER_HEAD`. The same goes for the entries in `confirmation.yml`.

## gui.yml

The `pool` slots hold the rotated items. There are as many items per rotation as `pool` slots. The other slots are `filler`.

```yaml
title: "<b><color:#2B2B2B>nyxon store</color></b>"
size: 54                      # 27 / 36 / 45 / 54
lore:
  price: "<gold>Price: </gold><yellow>{price} {currency}</yellow>"
  purchase-hint: "<gray>Click to <green>purchase</green>!</gray>"
slots:
  21: { type: "pool",   material: "BLACK_STAINED_GLASS_PANE", name: " " }
  22: { type: "pool",   material: "BLACK_STAINED_GLASS_PANE", name: " " }
  23: { type: "pool",   material: "BLACK_STAINED_GLASS_PANE", name: " " }
  0:  { type: "filler", material: "BLACK_STAINED_GLASS_PANE", name: " " }
```

## confirmation.yml

Confirmation menu. `info` shows the real item, with the shop lore.

```yaml
enabled: true
title: "<gold>Confirm Purchase</gold>"
size: 27

confirm: { slot: 11, material: "LIME_WOOL", name: "<green>Confirm</green>" }
cancel:  { slot: 15, material: "RED_WOOL",  name: "<red>Cancel</red>" }
info:    { slot: 13 }
filler:  { material: "GRAY_STAINED_GLASS_PANE", name: " " }
slots: {}
```

## Pool

Each file in `pools/` is a shop. The file name is the pool name: `/ns open <name>`.

MMOItems, with a currency other than the default:

```yaml
vip_sword:
  type: "mmoitems"
  mmoitems_type: "SWORD"
  mmoitems_id: "EPIC_SWORD"
  currency: "gems"
  price: 500
  weight: 50
  hidden: true
  max-purchases: 1
```

An item that runs console commands instead of giving an object. `{player}` is the buyer.

```yaml
daily_kits:
  type: "command"
  display-material: "NETHER_STAR"
  display-name: "<gold>Daily Kit"
  commands:
    - "kit daily {player}"
    - "eco give {player} 100"
  currency: "tokens"
  price: 25
  weight: 20
  max-purchases: 1
```

ItemsAdder:

```yaml
item2:
  type: "itemsadder"
  itemsadder-id: "namespace:my_custom_item"
  price: 300
  weight: 30
```

Vanilla:

```yaml
diamond_pack:
  type: "vanilla"
  material: "DIAMOND"
  display-name: "<aqua>Diamond Pack</aqua>"
  amount: 16
  price: 100
  weight: 80
  vip: true
```

Fields:

| Field | Use |
|---|---|
| `type` | `vanilla`, `mmoitems`, `itemsadder`, `command` |
| `material` | Vanilla material |
| `mmoitems_type`, `mmoitems_id` | MMOItems type and id |
| `itemsadder-id` | `namespace:item` id |
| `display-material` | GUI icon for `command` items. Default `COMMAND_BLOCK` |
| `commands` | Console commands. `{player}` is the buyer |
| `display-name` | MiniMessage name, optional |
| `amount` | Amount, default 1 |
| `currency` | CoinsEngine id. Falls back to `config.yml` |
| `price` | Price |
| `weight` | Draw weight. Higher means it shows up more often |
| `vip` | Requires `nyxonstore.vip` |
| `hidden` | Stays masked until clicked |
| `max-purchases` | Limit per rotation. `-1` = none |
| `slot` | Fixed slot, or `-1` for automatic placement |

Two players with the GUI open cannot exceed `max-purchases`.

## PlaceholderAPI

Identifier: `nyxonstore`.

| Placeholder | Value |
|---|---|
| `%nyxonstore_default_pool%` | Name of the default pool |
| `%nyxonstore_<pool>_rotation_time%` | Time to rotation (`Xd Xh Xm`) |
| `%nyxonstore_<pool>_rotation_time_seconds%` | Seconds to rotation |
| `%nyxonstore_<pool>_rotation_time_formatted%` | Countdown |
| `%nyxonstore_<pool>_item_<i>_name%` | Name or material at index i |
| `%nyxonstore_<pool>_item_<i>_price%` | Price |
| `%nyxonstore_<pool>_item_<i>_purchases%` | Purchases in this rotation |
| `%nyxonstore_<pool>_item_<i>_max%` | Maximum |
| `%nyxonstore_<pool>_item_<i>_soldout%` | `yes` / `no` |
| `%nyxonstore_<pool>_item_<i>_type%` | Item type |

## License

MIT. Nyxon / ModernStore.
