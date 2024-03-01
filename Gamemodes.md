# Tutorials
## Creating A New Gamemode
### 1. Identifying Gamemode's Hashname
Project Turmoil features a modular system which allows for simple and easy implementation of new gamemodes. This is done by first identifying the gamemode's hashname in Project Turmoil's Config:

**Turmoil.[Client/Server]/shared/Config.cs**
```C#
public static List<string> GamemodeList { get; set; } = new List<string>()
{
    "<your_gamemode_here>"
};
```
*Please Note: The gamemode's hashname should be all lowercase*
### 2. Creating Gamemode Environment
Next, you'll need to create the gamemode's environment where the scripts will be placed. Create a new folder in the `Turmoil.[Client/Server]/gamemodes` folder and name it after your gamemode. Inside that folder you'll need to create a `Init.cs` file and 2 folders named `modules` and `lib`.
**Example:**

![image](https://github.com/Syntx-Github/Project-Turmoil-Docs/assets/46846286/6945c318-4560-4613-b6b8-fdc9dda58641)

**BELOW IS DEPRECATED! WAIT FOR C# DOCUMENTATION

**For Client Only:**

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

AddEventHandler("Turmoil:LobbyLeft", function() -- This event is fired when a player leaves the lobby
    if Active == true then
        TerminateGamemodeEntry('freeroam') -- This function terminates all existing modules for the gamemode, and clears any data related to the gamemode.
        Active = false
    end
end)
```
### 3. Creating Gamemode Modules
Creating gamemode modules are very simple. Inside `/gamemodes/<YOUR_GAMEMODE>/modules`, you'll create a new lua file. Each lua file represents a module. To keep things clean, it's recommended to not make more than one module per file. Afterwards, you'll include the code for identifying the module like so:

**Server:**
```lua
Citizen.CreateThread(function()
    _module = GetServerModule("freeroam").New() -- Creates a new module for the gamemode
    function _module:Initiate() -- script that is loaded when the gamemode server module is initialized
        -- script here                                 
    end

    function _module:Kill() -- script that is loaded when the gamemode server module is terminated. 
        -- script here
    end
end)
```
**Client:**
```lua
Citizen.CreateThread(function()
    _module = GetClientModule("freeroam").New() -- Creates a new module for the gamemode
    function _module:Initiate() -- script that is loaded when the gamemode server module is initialized
        -- script here
    end

    function _module:Kill() -- script that is loaded when the gamemode server module is terminated. 
       -- script here
    end
end)
```