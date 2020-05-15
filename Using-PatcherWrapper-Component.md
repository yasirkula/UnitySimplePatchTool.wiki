For simple patcher integrations, you can use the **Patcher Wrapper** component to quickly create a customizable patcher with a number of properties and events. Most of these customization options have tooltips or explanatory texts to help you understand what is what. To fill the *Version Info URL* field, see [Generating versionInfoURL](https://github.com/yasirkula/SimplePatchTool/wiki/Generating-versionInfoURL).

PatcherWrapper has the following properties and functions:

`string RootPath { get; }`: calculated root path of the application

`string ExecutablePath { get; }`: calculated path of the application's executable

`SimplePatchTool Patcher { get; }`: the *SimplePatchTool* instance this component is using to check for updates/apply patches. You should not call *SetListener* on this instance since it would prevent PatcherWrapper's events from getting invoked

`void CheckForUpdates()`: starts checking for updates

`void ApplyPatch()`: starts updating the application

`void RunSelfPatcherExecutable()`: if this is a self patching app, runs the self patcher to finalize the update. This should only be called if the patcher reports a successful patch (i.e. the *Patch Successful* event is an ideal place to call this function)

`void LaunchApp()`: launches the app (i.e. starts the app located at *ExecutablePath*). Can be useful for launchers launching the main app

`void Cancel()`: cancels the currently running operation