# Tutorials
## Creating A New Gamemode
### 1. Identifying Gamemode's Hashname
Project Turmoil features a modular system which allows for simple and easy implementation of new gamemodes. This is done by first identifying the gamemode's hashname in Project Turmoil's Config:

**Config.lua**
```lua
Shared.Config.GamemodeList = { -- list of gamemodes to register in the server. ## REQUIRED FOR THE MODES TO WORK
    "GAMEMODES_HERE"
}
```
*Please Note: The gamemode's hashname should be all lowercase*
### 2. Creating Gamemode Environment
Next, you'll need to create the gamemode's environment where the scripts will be placed. Create a new folder in the `gamemodes` folder for client, server, and shared folders. Inside that folder you'll need to create a `main.lua` file and 2 folders named `modules` and `lib`.
**Example:**
![image](https://github.com/Syntx-Github/Project-Turmoil-Docs/assets/46846286/402fd352-047f-4cf4-817c-ba0912021046)

In `main.lua` we will include the necessary events for the gamemode. In this example, I will be using `freeroam` as the hashname.
```lua
local Active = false -- local bool that's toggled when the gamemode is launching/closing to prevent possible duplicate calls.

RegisterNetEvent("Turmoil:InitializeMode:Freeroam") -- For the events, Gamemode hashnames will have their first character capitalized.
AddEventHandler("Turmoil:InitializeMode:Freeroam", function() 
    if not Active then
        InitializeGamemodeEntry("freeroam") -- This function triggers all existing modules for the gamemode.
        Active = true
    end
end)

AddEventHandler("Turmoil:LobbyLeft", function() 
    if Active == true then
        TerminateGamemodeEntry('freeroam') -- This function terminates all existing modules for the gamemode, and clears any data related to the gamemode.
        Active = false
    end
end)
```