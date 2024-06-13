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

In `Init.cs` we will include the necessary base script for initializing the gamemode and its modules. I will be using `freeroam` as the hashname example.

**CLIENT**

```c#
// required references
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using CitizenFX.Core;
using Turmoil.Client.Lib;
using static Turmoil.Client.Lib.Global;
using static CitizenFX.Core.Native.API;

namespace Turmoil.Client.gamemodes.freeroam // namespace should always be Turmoil.Client.gamemodes.<GAMEMODE>
{
    internal class Init : BaseScript
    {
        public static string gamemode = "freeroam"; // identify gamemode string here
        private bool Active = false; // required bool

        [EventHandler("Turmoil:InitializeMode:Freeroam")] // Events in Turmoil for gamemodes should always be in this format: `Turmoil:<EVENT_NAME>:<GAMEMODE_FIRST_CAPS>`
        private void InitializeFreeroamPlayer([FromSource] string source, int index)
        {
            if (!Active)
            {
                DebugPrint("Client starting Freeroam");
                List<IModule> Modules = ModuleManager.GetModules(gamemode);
                ModuleManager.InitializeModules(Modules);
                Active = true;
            }
        }

        [EventHandler("Turmoil:LobbyLeft")]
        private void OnLobbyLeft([FromSource] string source)
        {
            if (Active)
            {
                List<IModule> Modules = ModuleManager.GetModules(gamemode);
                ModuleManager.TerminateModules(Modules);
                Active = false;
            }
        }

        public Init()
        {
            ModuleManager.RegisterModuleContainer(gamemode);

            IModule _TestActivity = new TestActivity(); // example module handler

            ModuleManager.AddModule(gamemode, _TestActivity);
            DebugPrint("[^3Client^7] Loaded Modules");
        }
    }
}
```

**SERVER**
```c#
using System;
using CitizenFX.Core;
using Turmoil.Server.Lib;
using static Turmoil.Server.Lib.Global;

namespace Turmoil.Server.gamemodes.freeroam // namespace should always be Turmoil.Server.gamemodes.<GAMEMODE>
{
    internal class Init : BaseScript
    {
        public static string gamemode = "freeroam"; // identify gamemode string here

        [EventHandler("Turmoil:InitializeNewLobby:Freeroam")]
        private void InitializeFreeroamLobby([FromSource] Player source, int index)
        {
            DebugPrint("Freeroam Lobby Loaded!");
        }

        [EventHandler("Turmoil:InitializeNewPlayer:Freeroam")]
        private void InitializeFreeroamPlayer(int source, int index)
        {
            DebugPrint("Player successfully joined a Freeroam Lobby!");
            Player player = Players[source];
            TriggerClientEvent(player, "Turmoil:InitializeMode:Freeroam");
        }

        public Init() 
        {
            ModuleManager.RegisterModuleContainer(gamemode);

            IModule _TestActivity = new TestActivity(); // example module handler

            ModuleManager.AddModule(gamemode, _TestActivity);

            
        }
    }
}
```

### 3. Creating Gamemode Modules
Creating gamemode modules are very simple. Inside `/gamemodes/<YOUR_GAMEMODE>/modules`, you'll create a new .cs file. Each .cs file represents a module. To keep things clean, it's recommended to not make more than one module per file. Afterwards, you'll include the code for identifying the module like so:

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Turmoil.Client.Lib;
using CitizenFX.Core;

using static Turmoil.Client.Lib.Global;
using static CitizenFX.Core.Native.API;

namespace Turmoil.Client.gamemodes.freeroam // namespace stays the same
{
    internal class TestActivity : IModule
    {
        private bool Active = false;
        public void Initiate()
        {
            Active = true;
            DebugPrint("[^5Freeroam^7] Test Module initiated for gamemode " + Init.gamemode);
        }

        public void Terminate()
        {
            Active = false;
            DebugPrint("[^5Freeroam^7] Test Module terminated for gamemode " + Init.gamemode);
        }
    }
}
```