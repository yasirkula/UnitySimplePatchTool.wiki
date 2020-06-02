Welcome to UnitySimplePatchTool's wiki! You are highly recommended to take a look at the [Glossary](https://github.com/yasirkula/SimplePatchTool/wiki/Glossary) before navigating around.

The [SimplePatchTool wiki](https://github.com/yasirkula/SimplePatchTool/wiki) is referenced throughout this wiki.

## Requirements

- in **Edit-Project Settings-Player**, change **Api Compatibility Level** to **.NET 2.0** or higher (i.e. don't use *.NET 2.0 Subset* or *.NET Standard 2.0*)
- *(optional)* in **Edit-Project Settings-Player**, enable **Run In Background** so that SimplePatchTool can continue running while the application is minimized/not focused

## Usage

1. [integrate SimplePatchTool to your project](Integrating-SimplePatchTool)
2. build the Unity project
3. [create your first patch and push it to the server of your choice](https://github.com/yasirkula/SimplePatchTool/wiki/Creating-Patches)
4. whenever you update the app, create another patch and push it to the server
5. each time you push a new patch to the server, your clients will automatically fetch it and keep themselves up-to-date

## Tutorials

- [Creating a self patching app](Self-Patching-App-Tutorial)
- [Creating a launcher](Launcher-Tutorial)

## Example Scenes

- [SelfPatchingAppDemo](Self-Patching-App-Tutorial): quickly create and test a self patching app
- [LauncherDemo](Launcher-Tutorial): create a launcher that can update itself with self patching, in addition to patching and launching a separate main app
- [MultiGameLauncherDemo](Multi-game-Launcher-Tutorial): an example scene to demonstrate how you can use SimplePatchTool with your own Steam-like game hubs
- [PatcherControlPanelDemo](Testing-Patches): test your patches with different configurations

Some of the example scenes use the [PatcherUI](https://github.com/yasirkula/UnitySimplePatchTool/blob/master/Plugins/SimplePatchTool/Demo/PatcherUI.cs) prefab to show *SimplePatchTool*'s progress to the user; feel free to use it in your own projects, as well:

![patcher_ui](https://github.com/yasirkula/UnitySimplePatchTool/blob/master/.github/Images/patcher-ui.png)

## Source Code

This plugin uses [SimplePatchTool](https://github.com/yasirkula/SimplePatchTool/)'s *SimplePatchToolCore* and *SimplePatchToolSecurity* modules without any modifications, so you can make any changes to these modules, rebuild them and replace the dll files at *Plugins/SimplePatchTool/DLL* with the updated ones.