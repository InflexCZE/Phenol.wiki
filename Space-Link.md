Space Link is Space Engineers plugin that facilitates direct connection of Phenol editor and the game. This enables live debugging of running scripts as well as easy deployment without need to  manually copy & paste generated codes.

## Get the Space Link
Latest build of Space Link is available on [Releases](https://github.com/InflexCZE/Phenol/releases/latest) page. <br>
First download `SpaceLink.zip` archive and extract it anywhere on your disk, then make the game load the plugin by adding
<br>
`-plugin PATH_TO_THE_PLUGIN/SpaceLink.dll`
<br>
to the launch arguments of the game. In case you run the game from Steam, go to game <nobr>Properties -> General -> Launch Options</nobr> and paste the line into the designated textbox.

## Deploy In-game script
With Space Link installed start the game, load empty world, build and power up Programmable block. Once done, you can press Deploy button in the Class editor to automatically compile and inject your script into the Programmable block to speed up your development iterations.
> Note that the editor will auto-inject first Programmable block it finds in the world. <br> 
> Should there be more than one, the editor will ask you to select one from a list.

![Deploy](Videos/Deploy.gif)

## Attach to Space Link
Space Link also allows real time script and mod debugging.<br>
First open Project Settings and select SpaceLink option from LifeLink dropdown menu and recompile/deploy the scrip. After that, press Attach button in the Class editor whenever there is a script code running in game to make the editor visualize current state of the script.
> Note that Space Link debugging needs to be enabled in the Project Settings before the script is deployed and/or compiled to inject it with debug annotations. This will introduce small performance penalty to the script so it is recommended to disable the SpaceLink injection for released scripts.

![Debug](Videos/ExampleMod.gif)