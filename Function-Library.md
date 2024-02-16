# Client Functions
## Global
### RequestEntityModel
```lua
RequestEntityModel(modelHash --[[ string ]])
```
*Used for requesting an entity's model*

### FreezePlayer
```lua
FreezePlayer(freeze --[[ bool ]])
```
*Freezes a player to their current coordinates*

### SafeSpawnPlayer
```lua
SafeSpawnPlayer(x --[[ number ]], y --[[ number ]], z --[[ number ]], heading --[[ number ]], fadeIn --[[ bool ]], maxHealth --[[ int ]])
```
*Safely places the player at the specified coords. Use this for placing the player far away, otherwise you'll fall through the ground. This also revives the player if they are dead.*

# Server Functions
## Global

## Lobby Manager
### SendClientEventToLobby
```lua
LobbyManager.SendClientEventToLobby(gametype --[[ string ]], index --[[ integer ]], event --[[ string ]], ... --[[ args ]])
```