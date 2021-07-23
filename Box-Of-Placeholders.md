Box Of Placeholders is a mod that adds placeholder for other mods.
You can download it from https://github.com/Patbox/BoxOfPlaceholders/releases

# List of placeholders:
## General:
- `%bop:ram_max%` / `%bop:ram_max/gb%` - Shows maximal amount of ram
- `%bop:ram_used%` / `%bop:ram_used/gb%` - Shows amount of used ram
- `%bop:ram_free%` / `%bop:ram_free/gb%` - Shows amount of free ram
- `%bop:ram_used_percent%` - Shows amount of used ram (as percent)
- `%bop:ram_free_percent%` - Shows amount of free ram (as percent)
- `%bop:animation/[id]%` - Shows animation based on id
- `%bop:mob_count%`/`%bop:mob_count/[group]%` - Shows amount of spawned mobs
- `%bop:mob_cap%`/`%bop:mob_cap/[group]%` - Shows maximum amount of mobs that can spawn is player's world


## [Luckperms](https://luckperms.net/):
- `%luckperms:prefix%` / `%luckperms:prefix/[number]%` - One or more prefixes of player
- `%luckperms:suffix%` / `%luckperms:suffix/[number]%` - One or more suffixes of player
- `%luckperms:prefix_if_in_group/[group]%` - Returns player's prefix, if they are in selected group (otherwise empty)
- `%luckperms:suffix_if_in_group/[group]%` - Returns player's suffix, if they are in selected group (otherwise empty)
- `%luckperms:primary_group%` - Returns player's primary group
- `%luckperms:group_expiry_time/[group]%` - Time after which player's group is removed
- `%luckperms:permission_expiry_time/[permission]%` - Time after which player's permission is removed

## [Plasmid](https://github.com/NucleoidMC/plasmid) - Not available on 1.17:
- `%plasmid:active_game%` - Name of player's active game
- `%plasmid:player_count%` - Number of players (including spectators) in player's active game
- `%plasmid:gamechannel_player_count/[id]%` - Number of players in selected gamechannel
- `%plasmid:gamechannel_name/[id]%` - Name of gamechannel

## [Get Off My Lawn](https://www.curseforge.com/minecraft/mc-mods/get-off-my-lawn)
- `%goml:claim_owners%`/`%goml:claim_owners/[No owners text]%` - Returns list of claim owners
- `%goml:claim_owners_uuid%`/`%goml:claim_owners_uuid/[No owners text]%` - Returns list of claim owners (as uuids)
- `%goml:claim_trusted%`/`%goml:claim_trusted/[No trusted text]%` - Returns list of trusted players
- `%goml:claim_trusted_uuid%`/`%goml:claim_trusted_uuid/[No trusted text]%` - Returns list of trusted players (as uuids)
- `%goml:claim_info%`/`%goml:claim_info/[no claim text]/[player can build]/[player can't build]%` - Returns list of trusted players (variables: `${owners}`, `${owners_uuid}`, `${trusted}`, `${trusted_uuid}`, `${anchor}`)

## [Vanish](https://www.curseforge.com/minecraft/mc-mods/vanish)
- `%vanish:safe_online%` - Returns (safe) number of player's online
- `%vanish:invisible_player_count%` - Number of player's using vanish
