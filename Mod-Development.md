[The MelonWiki Quick Start](https://melonwiki.xyz/#/modders/quickstart?id=quick-start) guide is accurate for use with Lemon.
TODO
Update the MelonWiki's Android section for the update

Standard assemblies (primarily MelonLoader.dll) use .NET 8 for compilation, so your mod may need to be built with .NET 8 if you are not cross-compiling for standard MelonLoader. However, the differences between Lemon and Melon should be small enough to where you can reference the PC version for quest just fine.

A few extra things, to check if the user is running Lemon you can use either
  - `MelonUtils.CurrentPlatform == (MelonPlatformAttribute.CompatiblePlatforms)3` if you're using base MelonLoader assemblies
  - `MelonUtils.CurrentPlatform == MelonPlatformAttribute.CompatiblePlatforms.ANDROID` if you're using LemonLoader assemblies

TODO
Test this, I don't actually know if it works properly on Android.

Lemon 0.2.0 has implemented the NativeLibrary helper class from MelonLoader, meaning you can load custom native libraries that were not packed into the game's APK. See the [NativeLibrary class](https://github.com/LemonLoader/MelonLoader/blob/lemon/MelonLoader/Utils/NativeLibrary.cs) for more information.