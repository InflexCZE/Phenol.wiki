Phenol is standalone visual scripting editor oriented specifically for Progammable Block scripts and Mods for [Space Engineers](https://www.spaceengineersgame.com/) sandbox game. <br>
This guide will walk you though initial setup of the editor, scripting project and optionally setup of the game itself for easy deployment and debugging.

## Get the Editor
Prebuilt binaries of the latest Phenol editor can obtained from [Releases](https://github.com/InflexCZE/Phenol/releases/latest) page. <br>
Simply download `PhenolEditor.zip` archive, extract it anywhere on your disk, locate `PhenolEditor.exe` and start it. <br>
Empty editor should open.
![EmptyEditor](Images/EmptyEditor.png)

> Note that Phenol requires Microsoft .NET Framework to run.<br>
> It usually comes preinstalled with the MS Windows operating system and it is also required by Space Engineers so you should already have it installed.<br>
> If not, you can download it from official source: https://dotnet.microsoft.com/download/dotnet-framework

## My first script
In-game scripts, also known as programmable block scripts, are logic scripts of limited size usually leveraged for simple automation or remote communication. These scripts can't break the rules of the game and can't perform any action that regular non-admin player could do in the game world.<br>

While it is possible to setup new scripting project from scratch, there are no real benefits in that so it's recommended to use pre-configured example script for easy start. To do that, extract `ExampleScript.zip` package available from [Releases](https://github.com/InflexCZE/Phenol/releases/latest) page anywhere on your disk. In the Phenol editor click "Project" button, then "Open project" and finally point the editor to location of your project. The editor should load the project and will attempt to locate your SE installation to load game references (It will prompt if it can't be found at usual locations). After that it should present you with single script class `ExampleScript.Program` that is in the project. Click on the class name to open Class editor. <br>
![Class Editor](Images/ClassEditor.png)

In the Class editor you should see number of Methods defined in this class in the top left list as well as list of declared class constructors right bellow. Finally there is list of class variables at the bottom left. Double click any of the methods to populate central section of the editor with logic nodes of the given method. This is the actual script that will be executed.<br>

At this point you can hit Compile button to translate the visual script into C# code that can be executed by the game and navigate to `Compiled` sub-folder in your project, the generated C# code should be there. Open it with any text editor, copy the entire file and paste (replace) it's content into Programmable block's field for program. This process will get much simpler if you also setup Space Link, more on that later.
> Example script expects target grid to have set of lights to animate. <br>
You can use [Example blueprint](https://github.com/InflexCZE/Phenol/tree/master/Assets/ExampleGrid) so you don't have to build it yourself.

Your result should look like this <br>
![ExampleScript](Videos/ExampleScript.gif)

## My first mod
Mods are more powerful compared to in-game scripts. Besides having access to all features of in-game script, mods can also break and/or make new game rules as well as perform admin and other tasks that require elevated privileges. While modding feature set in SE is still somewhat limited, especially in terms of access to the core engine and host system, access to gameplay is almost unlimited and can be altered extensively. <br>

While it is possible to setup new scripting project from scratch, there are no benefits in that so it's recommended to use pre-configured example script for easy start. To do that, extract `ExampleScript.zip` package available from [Releases](https://github.com/InflexCZE/Phenol/releases/latest) page to `%appdata%\SpaceEngineers\Mods`, then locate `ExampleMod.netpp` and open it in any text editor. You should see plan text XML document with multiple references to SpaceEngineers. In case your SE installation location differs from the one used in the example project, simply fix the paths to match your configuration. Once done, save the file and close the text editor.
> Technically you can extract the project anywhere on your disk for development purposes, but `%appdata%` is the only place where the game looks for mods so this location is not negotiable should you want to load the mod into the game.

With preconfigured project on your disk, click "Project" button in the Phenol editor, then "Open project" and finally point the editor to location of your project. The editor should load the project and present you with single script class `ExampleMod.SensorLogic` that is in the project. Click on the class name to open Class editor. <br>

In the Class editor you should see number of Methods defined in this class in the top left list as well as list of declared class constructors right bellow. Finally there is list of class variables at the bottom left. Double click any of the methods to populate central section of the editor with logic nodes of the given method. This is the actual script that will be executed.<br>

At this point you can hit Compile button to translate the visual script into C# code that can be executed by the game. Finally create new SE world, add `ExampleMod` into the active mod list and load the world.

Your result should look like this <br>
![ExampleMod](Videos/ExampleMod.gif)

## Space Link
You may have noticed in the videos above that the editor is automatically visualizing current state of the script execution. This is possible thanks to Space Link. For easy deployment and debugging of in-game scripts as well as mods, please read dedicated [[Space Link chapter|Space-Link]].