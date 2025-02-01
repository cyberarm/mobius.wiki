# Chat Commands
```
!auth
    Help: !auth <nickname> - Authenticates <nickname>, if their permissions level is below or the same as your own.
    Aliases: 
    Groups: admin, mod
```

```
!rules
    Help: Show server rules
    Aliases: 
    Groups: ingame
```

```
!coop_info
    Help: Reports co-op configuration
    Aliases: !ci
    Groups: ingame
```

```
!botcount
    Help: Reports number of bots configured
    Aliases: !bc
    Groups: ingame
```

```
!bot_diff
    Help: Reports bot difficulty (bots per player)
    Aliases: !bd
    Groups: ingame
```

```
!bot_limit
    Help: Reports bot limit
    Aliases: !botl
    Groups: ingame
```

```
!friendless_player_count
    Help: Reports friendless player count
    Aliases: !fpc
    Groups: ingame
```

```
!coop
    Help: !coop <team>
    Aliases: 
    Groups: admin, mod, director
```

```
!versus
    Help: !versus NOW/NEXT - Switch to Player vs. Player for this or next round.
    Aliases: 
    Groups: admin, mod, director
```

```
!versus_bot_padding
    Help: !vbp - Number of bots on each team along side players, 0 is disabled and uses map settings configured bot count.
    Aliases: !vbp
    Groups: admin, mod, director
```

```
!set_versus_bot_padding
    Help: !svbp <number> - Set number of bots to have on each team along side players, 0 to disable and use map settings configured bot count.
    Aliases: !svbp
    Groups: admin, mod, director
```

```
!set_bot_diff
    Help: !set_bot_diff <bots_per_player>
    Aliases: !sbd
    Groups: admin, mod, director
```

```
!set_bot_limit
    Help: !set_bot_limit <total_bots> - Max bots permitted
    Aliases: !sbl
    Groups: admin, mod, director
```

```
!set_friendless_player_count
    Help: !set_friendless_player_count <player_count> - Disables friendly bots after player count is reached
    Aliases: !sfpc
    Groups: admin, mod, director
```

```
!bounty
    Help: !bounty [<nickname>] [<amount>] - Places a bounty on <nickname> that will be paid out to their killer OR see their current bounty by not specifying amount.
    Aliases: !b
    Groups: ingame
```

```
!vc_info
    Help: !vc_info - List players in voice channels
    Aliases: !vci
    Groups: ingame
```

```
!vc_lobby
    Help: !vc_lobby - Moves everyone in teamed voice channels into lobby channel
    Aliases: !vcl
    Groups: admin, mod
```

```
!vc_teamed
    Help: !vc_teamed - Moves known players from lobby channel into teamed voice channels
    Aliases: !vct
    Groups: admin, mod
```

```
!vc_move
    Help: !vc_move <discord name> <team or lobby> - Moves Discord user from lobby or teamed channel in to lobby or teamed channel (Moving player between teamed channels may not work if their nickname matches their Discord name and the teamed channel isn't the team they're on)
    Aliases: !vcm
    Groups: admin, mod
```

```
!donate
    Help: !donate <nickname> [<amount>]
    Aliases: !d
    Groups: ingame
```

```
!teamdonate
    Help: !teamdonate [<amount>]
    Aliases: !td
    Groups: ingame
```

```
!undonate
    Help: !undonate - Undo last donation (limited to 5 seconds)
    Aliases: !ud
    Groups: ingame
```

```
!conyard
    Help: !conyard <nickname> [<repair amount>] - Make player a living Construction Yard that repairs their teams buildings by <repair amount> until they're killed.
    Aliases: 
    Groups: admin, mod
```

```
!remix
    Help: !remix NOW - Remix teams
    Aliases: 
    Groups: admin, mod
```

```
!gameover
    Help: !gameover NOW
    Aliases: 
    Groups: admin, mod, director
```

```
!setnextmap
    Help: !setnextmap <mapname>
    Aliases: !snm
    Groups: admin, mod, director
```

```
!maps
    Help: !maps
    Aliases: 
    Groups: admin, mod, director
```

```
!time
    Help: !time 5[{s,m,h}]
    Aliases: 
    Groups: admin, mod, director
```

```
!force_team_change
    Help: !force_team_change <nickname> [<team name or id>]
    Aliases: !ftc
    Groups: admin, mod
```

```
!revive
    Help: !revive <team> <building preset>
    Aliases: 
    Groups: admin, mod
```

```
!spawn
    Help: !spawn <z> <vehicle preset>
    Aliases: 
    Groups: admin, mod
```

```
!spectate
    Help: !spectate [<nickname>]
    Aliases: 
    Groups: admin, mod
```

```
!setspeed
    Help: !setspeed [<nickname>] speed - 4.x only
    Aliases: 
    Groups: admin, mod
```

```
!nextmap
    Help: !nextmap
    Aliases: !n, !next
    Groups: ingame
```

```
!rotation
    Help: !rotation
    Aliases: !r, !rot
    Groups: ingame
```

```
!ping
    Help: !ping [<nickname>]
    Aliases: 
    Groups: ingame
```

```
!vlimit
    Help: !vlimit - Reports vehicle limit
    Aliases: 
    Groups: ingame
```

```
!alimit
    Help: !alimit - Reports air vehicle limit
    Aliases: 
    Groups: ingame
```

```
!nlimit
    Help: !nlimit - Reports naval vehicle limit
    Aliases: 
    Groups: ingame
```

```
!mlimit
    Help: !mlimit - Reports mine limit
    Aliases: 
    Groups: admin, mod
```

```
!svlimit
    Help: !svlimit <limit> - Set vehicle limit
    Aliases: 
    Groups: admin, mod
```

```
!salimit
    Help: !salimit <limit> - Set air vehicle limit
    Aliases: 
    Groups: admin, mod
```

```
!snlimit
    Help: !snlimit <limit> - Set naval vehicle limit
    Aliases: 
    Groups: admin, mod
```

```
!smlimit
    Help: !smlimit <limit> - Set mine limit
    Aliases: 
    Groups: admin, mod
```

```
!setjoin
    Help: !setjoin [<join text>] - Sets a message shown when you join the server (limit: 180 characters)
    Aliases: 
    Groups: ingame
```

```
!setjoincolor
    Help: !setjoincolor <hexadecimal color> - Sets join message color. e.g. !setjoincolor ff88ff
    Aliases: 
    Groups: ingame
```

```
!viewjoin
    Help: !viewjoin - Shows message shown when you join the server, if set.
    Aliases: 
    Groups: ingame
```

```
!botmapqueue
    Help: !bmq - Displays bots playercount queue remaining maps.
    Aliases: !bmq
    Groups: admin, mod, director
```

```
!lowplayermapqueue
    Help: !lmq - Displays low playercount queue remaining maps.
    Aliases: !lmq
    Groups: admin, mod, director
```

```
!highplayermapqueue
    Help: !hmq - Displays high playercount queue remaining maps.
    Aliases: !hmq
    Groups: admin, mod, director
```

```
!ban
    Help: !ban <nickname> <reason>
    Aliases: 
    Groups: admin, mod
```

```
!unban
    Help: !unban <nickname>
    Aliases: 
    Groups: admin, mod
```

```
!kick
    Help: !kick <nickname> <reason>
    Aliases: 
    Groups: admin, mod
```

```
!warn
    Help: !warn <nickname> <reason>
    Aliases: 
    Groups: admin, mod
```

```
!mute
    Help: !mute <nickname> <reason>
    Aliases: 
    Groups: admin, mod
```

```
!unmute
    Help: !unmute <nickname>
    Aliases: 
    Groups: admin, mod
```

```
!add_tempmod
    Help: !add_tempmod <nickname>
    Aliases: !atm
    Groups: admin, mod
```

```
!add_tempdirector
    Help: !add_tempdirector <nickname>
    Aliases: !atd
    Groups: admin, mod, director
```

```
!remove_tempmod
    Help: !remove_tempmod <nickname>
    Aliases: !rtm
    Groups: admin, mod, director
```

```
!remove_tempdirector
    Help: !remove_tempdirector <nickname>
    Aliases: !rtd
    Groups: admin, mod, director
```

```
!mods
    Help: !mods - shows list of in game staff
    Aliases: !staff, !m
    Groups: ingame
```

```
!debug_player
    Help: !debug_player <nickname> - Print out PlayerData for player
    Aliases: !dp
    Groups: admin, mod
```

```
!audit
    Help: !audit <nickname> - Print out all data for matching nickname(s) and associated ip(s)
    Aliases: !a
    Groups: admin, mod
```

```
!recommend
    Help: !rec <nickname> <comment> - Recommend another player for good teamplay, etc.
    Aliases: !rec
    Groups: ingame
```

```
!n00b
    Help: !n00b <nickname> <comment> - Mark another player as a n00b.
    Aliases: !noob
    Groups: ingame
```

```
!recommendations
    Help: !recs - Shows your current recommendations.
    Aliases: !recs
    Groups: ingame
```

```
!teamplayers
    Help: !tp - Displays all teamplayers.
    Aliases: !tp
    Groups: ingame
```

```
!shown00bs
    Help: !n00bs - Displays all n00bs.
    Aliases: !shownoobs, !n00bs, !noobs
    Groups: ingame
```

```
!recignore
    Help: !recignore <nickname> - Disables recommendations for a specific user.
    Aliases: 
    Groups: admin, mod
```

```
!recallow
    Help: !recallow <nickname> - Enables recommendations for a specific user.
    Aliases: 
    Groups: admin, mod
```

```
!stuck
    Help: Become unstuck, maybe.
    Aliases: 
    Groups: ingame
```

```
!killme
    Help: Kill yourself
    Aliases: 
    Groups: ingame
```

```
!killcancel
    Help: Cancel !killme
    Aliases: !kc
    Groups: ingame
```

```
!swap
    Help: !swap - Request to swap teams
    Aliases: !rtc
    Groups: ingame
```

```
!swapcancel
    Help: !swapcancel - Cancel swap request
    Aliases: 
    Groups: ingame
```

```
!tag
    Help: !tag <nickname> <tag>
    Aliases: 
    Groups: admin, mod
```

```
!tagself
    Help: !tagself <tag>
    Aliases: 
    Groups: ingame
```

```
!score
    Help: !score - Reports the score of the current Tournament game
    Aliases: 
    Groups: ingame
```

```
!tournament
    Help: !tournament [<soldier_preset>, [<duration in minutes>]] - Evicts all players from vehicles and forces everyone to play as <soldier_preset>
    Aliases: 
    Groups: admin, mod, director
```

```
!lastmanstanding
    Help: !lastmanstanding [<soldier_preset>, [<duration in minutes>]] - Evicts all players from vehicles and forces everyone to play as <soldier_preset>, on death they become ghosts.
    Aliases: 
    Groups: admin, mod, director
```

```
!infection
    Help: !infection [<survivor_preset>, [<infected_preset>], [<duration in minutes>]] - Evicts all players from vehicles and forces everyone to play as <hunter_preset> and <infected_preset>, on death they become infected.
    Aliases: 
    Groups: admin, mod, director
```

```
!infect
    Help: !infect <nickname> - Manually infect player.
    Aliases: 
    Groups: admin, mod
```

```
!auto_tournament
    Help: !auto_tournament [<duration in minutes>] - Starts a Tournament game that will cycle through configured presets
    Aliases: !autot
    Groups: admin, mod, director
```

```
!auto_lastmanstanding
    Help: !auto_lastmanstanding [<duration in minutes>] - Starts a Last Man Standing game that will cycle through configured presets
    Aliases: !autolms
    Groups: admin, mod, director
```

```
!auto_infection
    Help: !auto_infection [<duration in minutes>] - Starts an Infection game that will cycle through configured presets
    Aliases: !autoi
    Groups: admin, mod, director
```

## Builtin Commands
```
!fds
    Help: !fds <command> - Issue command directly to fds.
          Use a percent sign followed by a nickname to replace it with player ID, e.g. !fds fly %cyberarm
          Use a percent sign followed by an exclamation mark to run command for all players, e.g. !fds fly %!
    Aliases:
    Groups: admin
```

```
!enable
    Help: !enable <plugin_name> - Enables plugin, if it exists.
    Aliases:
    Groups: admin
```

```
!reload
    Help: !reload <plugin_name> - Reloads plugin, if it exists.
    Aliases:
    Groups: admin
```

```
!disable
    Help: !disable <plugin_name> - Disables plugin, if it exists.
    Aliases:
    Groups: admin
```

```
!plugins
    Help: !plugins - Lists available plugins, and their enabled/disabled status.
    Aliases:
    Groups: admin
```

```
!reload_config
    Help: !reload_config - Reloads Mobius configuration.
    Aliases:
    Groups: admin
```

```
!help
    Help: !help <command> - Sends <command> help to command issuer. List of commands is based on command issuer's group.
    Aliases:
    Groups: ingame
```

```
!vote
    Help: !vote [vote] - Reports current vote or starts a vote.
    Aliases: !v
    Groups: ingame
```

```
!yes
    Help: !yes - Votes yes to the currently active vote.
    Aliases:
    Groups: ingame
```

```
!no
    Help: !yes - Votes yes to the currently active vote.
    Aliases:
    Groups: ingame
```