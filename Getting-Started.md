# Getting Started
This page will show you what you need to get started with modding in R.E.P.O.

## Getting Visual Studio 2022
To get Visual Studio 2022, go [here](https://visualstudio.microsoft.com/vs/).

Then, in the installer window, make sure in Workloads, you select ".NET desktop development".

After that, go to Individual components, and select .NET Framework 4.8 SDK **(If you end up having issues with 4.8 later down the line, try 4.7.2!)**

## Getting BepInEx
To get BepInEx, go [here](https://thunderstore.io/c/repo/p/BepInEx/BepInExPack/). **(Make sure you get this EXACT VERSION!)**

If you already have BepInEx in somewhere like your R.E.P.O. game or profile directory, and it's the right version, you can skip this.

## Creating Your First Mod
Open Visual Studio 2022, create a new project, and in the templates search bar, search for "Class Library", and select "Class Library (.NET Framework)", make sure it says C#!

Name your project and put it in a directory of your choice, and select ".NET Framework 4.8" (or 4.7.2 if you are having issues with 4.8) as the framework!

## Setting Up Your First Mod
Feel free to rename the class name to something like ```Plugin.cs```.

Now, let's setup the references, right click on your project (Not the solution!), and click Add -> Reference.

![image](https://github.com/user-attachments/assets/e25b7379-69b3-483a-857e-5f47db880495)

You should now see a window pop up that looks like this, click on Browse.

Select the following BepInEx .dll files (BepInEx -> core):
> ```0Harmony.dll```\
> ```BepInEx.dll```\
> ```BepInEx.Harmony.dll``` (Just in case?)

Now, select the following Unity .dll files (REPO_Data -> Managed):
> ```Assembly-CSharp.dll```\
> ```UnityEngine.dll```\
> ```UnityEngine.CoreModule.dll```

If you're going to be doing anything with UI, or something else, you'll need to add the .dll file for it.\
If you're going to be doing anything with networking, be sure to add the Photon .dll files.

## Writing Your First Mod
Now, it's finally time to get to writing!

Let's start by adding BepInEx and UnityEngine as using directives, setting up our BepInPlugin, and also inheriting from the BaseUnityPlugin class: 
```csharp
using BepInEx;
using UnityEngine;

[BepInPlugin(modGUID, modName, modVersion)]
public class Plugin : BaseUnityPlugin
{
    public const string modGUID = "Author.ModName";
    public const string modName = "ModName";
    public const string modVersion = "0.0.0";
}
```

Then, we can make a simple log message on Awake()!
```csharp
void Awake()
{
    Logger.LogInfo($"{modGUID} has awoken!");
}
```

Although it's not really anything, it's a good start!

## Building Your First Mod
Now we can build our mod, press CTRL + B on your keyboard, and let it build! It might take a bit for the first build to finish.

![image](https://github.com/user-attachments/assets/fc03adf3-8fd1-4069-a778-401d706c37fa)

Now we have our .dll file! Now just go to the directory in the output, and copy the .dll file to your BepInEx/plugins folder!

Make sure to set Logging.Console to true in BepInEx/config/BepInEx.cfg:
```
[Logging.Console]

## Enables showing a console for log output.
# Setting type: Boolean
# Default value: false
Enabled = true
```

You should now see your message in the console! Congratulations!\
![image](https://github.com/user-attachments/assets/52dc26c8-55f8-4627-b84b-51cce80fd766)
