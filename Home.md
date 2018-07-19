```FPP: Unchanged
FSpectate: Disable
GPrimeVote: Deleted
Hobo: Nothing
Jobs: Nothing
Logging: Nothing
AFK: Nothing
Animations: Nothing
CPPI: Nothing
DarkRPMsg: Nothing
DeathPOV: Nothing
DermaSkin: Nothing
DoorSytem: Nothing
Sleep: Nothing
Workarounds: Nothing
Voting: Nothing
Positions: Nothing
Police: Nothing
Playerscale: Nothing
F4Menu: Nothing

EntDamage: Copy Over
Events: Copy Over
Scoreboard: Copy Over
Shit: Merge with Noob
Trading: Copy Over

Chat:
cl_chat.lua
- Needs Disguise Kits
cl_chatlisteners.lua
- Needs Ghost
cl_interface.lua
- Identical
sh_chatcommands.lua
- Noob Advert vs DarkRP Advert
sv_chat.lua
- Needs Disguise Kits
- Needs Ghost
sv_chatcommands.lua
- Noob Advert vs DarkRP Advert
sv_interface.lua
- Nothing

hitmenu:
cl_init.lua: Nothing
cl_interface.lua: Nothing
cl_menu.lua: Needs Revenge System: "canRequestHit"
sh_init.lua: Add CP Check
sh_interface.lua: Nothing
sv_init.lua: Nothing
sv_interface: Nothing

hud:
cl_hud.lua: Photon Hud; IsGhost ; "Background"; Spectate Check ; "NPGUI" ; Needs Revenge
cl_interface.lu: Nothing
hud2.lua: Noob Player Hud
sv_admintell.lua: Nothing

Hunger:
cl_f4foodtab.lua: "HungerMod_F4Tabs" return true
cl_init.lua: Nothing
sh_commands.lua: Nothing
sh_init.lua: Job/Entity added here?
sh_interface.lua: Nothing
sv_hungermod.lua: Zombie Hunger Mod; "hookStub"
sv_interface.lua: Nothing
sv_player.lua: Hook "playerStarved" add a notification

Languages:
sh_english.lua: Advert string; hitman-no-cp; hitman-no-dead
sh_interface.lua: Nothing
sh_language: Nothing

Medic:
cl_init.lua: Have to add
sh_init.lua: Nothing
sh_interface.lua: Nothing\

Money:
sv_money.lua: Trading; "playertGaveMoney"; "CreateCheque"

Base:
sh_playerclass.lua: Player/Weapon Color
sv_gamemode_functions.lua:
- GM:UpdatePlayerSpeed
- GM:PlayerSpawn
- GM:PlayerDisconnected - "PersistentEntityWhiteList"
- "UpdatePlayerSpeed"
sv_purchasing.lua: Beast Event Ammo Price
sv_util.lua: "talkToRange" Disguise
```