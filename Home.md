# This project was made in an attempt to make runtime DLL load / pre-complied c# scripts.

The project has some problems regarding how the assetbundle load a prefab:
dynimically loaded DLL seems to not allow assetbundle to find the correct assembly/Namespace/assets despite the 
fact that I can do it myself without any problems:

_______________________________________________
### TestCase Scenario:

### A) STATIC DLL

To check if the DLL are working when they are static:
1) open the scene "Assets/Scenes/StaticScene"
2) Copy "DynamicDLL/Data/DynamicModule.dll" inside your Asset Folder
3) Make sure the script inside "Assets/Scripts/Runtime/PluginStatic" are NOT commented
4) Check the prefab "Assets/Content/plugin_core/plugin_core_assets/Player" has a PlayerScript Monobehavior with a speed of 2.0f.
5) Build The Asset Bundle using ModularGames/BuildAssetsBundles/Windows 
(Button is between your components and your window button in UnityEditor)

5) Hit the play button
6) Move The "Egg" player using zqsd

If the player move that means : 
-The Asset Bundle works, has a valid reference to DynamicModule.dll|DynamicModule|PlayerScript(Assembly|Namespace|Class)
-The DLL works fine if statically loaded from the UnityEditor before runtime


______________________________________
### B) DYNAMIC DLL

To check if the DLL are working when they are dynimically loaded:
1) open the scene "Assets/scenes/DynamicScene"
2) Remove the DynamicDLL from the Asset Folder (no more preloaded, only load at runtime from outside the project)
3) Comment the script "Assets/Scripts/Runtime/PluginStatic", PlayerScript is now an unknown symbol
4) Make sur to NOT build the AssetBundle! NOT BUILD IT ! should be build with scenario 1 only to keep valid ref to PlayerScript
5) hiy play button

Expected result:
Dynimically load the prefab with the script attached to it. Allwo player to move using zqsd.

Actual results:
The script PlayerScript cannot be resolved for some reason. Possibly the DLL is not loaded correcly
Scenario 3 will show however that the DLL seems to e correcly loaded:
_____________________________

### C) DYNAMIC DLL, LOAD SYMBOLS

When Dynimically loaded, check if PlayerScript exist.
1) open the scene "Assets/scenes/AlternativeDynamicScene"
2) Remove the DynamicDLL from the Asset Folder (no more preloaded, only load at runtime from outside the project)
3) Comment the script "Assets/Scripts/Runtime/PluginStatic", PlayerScript is now an unknown symbol
4) Make sur to NOT build the AssetBundle! NOT BUILD IT ! should be build with scenario 1 only to keep valid ref to PlayerScript
5) hiy play button

Results:

The Prefab is loaded with a missing reference to PlayerScript.
However, insed of gettingComponent<PlayerScript> we add the component
The component is successfully added to the prefab and the player can move using zqsd.

_________________________

### Summary:
It seems that assetBundles do not ccheck for the loaded assembly when trying to resolve monobehavior symbols.
I loaded my assembly using thoose scripts:

"""

    static byte[] loadFile(string filename)
    {
        FileStream fs = new FileStream(filename, FileMode.Open);
        byte[] buffer = new byte[(int)fs.Length];
        fs.Read(buffer, 0, buffer.Length);
        fs.Close();

        return buffer;
    }

    Assembly AddAssemblyToDomain(string AssemblyPath)
    {
        byte[] rawAssembly = loadFile(AssemblyPath);
        return AppDomain.CurrentDomain.Load(rawAssembly);
    }


"""
are they wrong ? tell me on my forum post!

https://answers.unity.com/questions/1584625/dynamic-dll-assetbundle-prefab-missing-component-e.html