Space Link is Space Engineers plugin that facilitates direct connection of Phenol editor and the game. This enables live debugging of running scripts as well as easy deployment without need to  manually copy & pasting generated codes.

## Get the Space Link
Latest build of Space Link can be obtained from [Releases](https://github.com/InflexCZE/Phenol/releases/latest) page. <br>First download `SpaceLink.zip` archive and extract it anywhere on your disk, then make the game load the plugin by adding <nobr>`-plugin PATH_TO_THE_PLUGIN/SpaceLink.dll`</nobr> to the launch arguments of the game. In case you run the game from Steam, go to game <nobr>Properties -> General -> Launch Options</nobr> and paste the line into the designated textbox.

## Deploy In-game script
With Space Link installed, you can press Deploy button in Class editor whenever game session (e.g. world) is loaded to automatically compile and inject script into Programmable block to speed up your development iterations.
> Note that auto-deploy will inject first PB in the world the tool finds. This will be refined with proper GUI selection in later versions.

![Deploy](Videos/Deploy.gif)

## Attach to Space Link
Space Link also allows real time script and mod debugging.<br>
First open Project Settings and select SpaceLink option from LifeLink dropdown menu and recompile/deploy the scrip. After that, press Attach button in the Class editor whenever there is a script code running in game to make the editor visualize current state of the script.
> Note that Space Link debugging needs to be enabled in the Project settings before the script is deployed and/or compiled to inject it with debug annotations. This will introduce small performance penalty to the script so it is recommended to disabled debug injection for released scripts.

![Debug](Videos/ExampleMod.gif)