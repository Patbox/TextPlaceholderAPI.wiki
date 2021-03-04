Box Of Placeholders is a mod that adds placeholder for other mods.
You can download it from https://github.com/Patbox/BoxOfPlaceholders/releases

# List of placeholders:
## General:
- `%bof:ram_max%` / `%bof:ram_max/gb%` - Shows maximal amount of ram
- `%bof:ram_used%` / `%bof:ram_used/gb%` - Shows amount of used ram
- `%bof:ram_free%` / `%bof:ram_free/gb%` - Shows amount of free ram
- `%bof:ram_used_percent%` - Shows amount of used ram (as percent)
- `%bof:ram_free_percent%` - Shows amount of free ram (as percent)
- `%bof:animation/[id]%` - Shows animation based on id


## [Luckperms](https://luckperms.net/):
- `%luckperms:prefix%` / `%luckperms:prefix/[number]%` - One or more prefixes of player (unparsed!)
- `%luckperms:suffix%` / `%luckperms:suffix/[number]%` - One or more suffixes of player (unparsed!)
- `%luckperms:prefix_if_in_group/[group]%` - Returns player's prefix, if they are in selected group (otherwise empty)
- `%luckperms:suffix_if_in_group/[group]%` - Returns player's suffix, if they are in selected group (otherwise empty)
- `%luckperms:primary_group%` - Returns player's primary group
- `%luckperms:group_expiry_time/[group]%` - Time after which player's group is removed
- `%luckperms:permission_expiry_time/[permission]%` - Time after which player's permission is removed

## [Plasmid](https://github.com/NucleoidMC/plasmid):
- `%plasmid:active_game%` - Name of player's active game
- `%plasmid:player_count%` - Number of players (including spectators) in player's active game
- `%plasmid:gamechannel_player_count/[id]%` - Number of players in selected gamechannel
- `%plasmid:gamechannel_name/[id]%` - Name of gamechannel

## [Vanish](https://www.curseforge.com/minecraft/mc-mods/vanish)
- `%vanish:safe_online%` - Returns (safe) number of player's online
- `%vanish:invisible_player_count%` - Number of player's using vanish

## [MiniMessage](https://docs.adventure.kyori.net/minimessage.html)
- `%minimessage:parse/[text]%` - Returns parsed minimessage
- `%minimessage:parse_placeholders/[text]%` - Returns parsed minimessage with placeholders (use alternative formatting - `{id:type}`/`{id:type/data}`)
- `%minimessage:placeholder/[placeholder]%` - Parses placeholder with minimessage (works with luckperms, example `%minimessage:placeholder/luckperms:prefix%`) 
