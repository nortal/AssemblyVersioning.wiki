**I get "duplicate 'AssemblyConfiguration' attribute" or "duplicate 'FileVersion' attribute" on build?**

The generated attribute already exists in the project. Usually as the default contents of _AssemblyInfo.cs_ file. To fix this ensure the generated attribute is not already declared somewhere else in the project.

If you want to skip generating any attribute then configure the attribute to use generator "Skip" in the _Nortal.Utilities.AssemblyVersioning.props_ file.

**AssemblyVersiong Dll is sometimes not removed when I uninstall the nuget package. Is this a bug?**

This only happens when used from within Visual Studio and build triggered the dll to be loaded to memory and locked on disk. To remove the dll then restart Visual Studio before uninstalling the package.

**I don't like to have "_tools" folder in my project. How do I relocate the contents?** 

You can relocate this to any other location but if you do then you have to adjust your csproj file to find the custom task. For example:
```xml
<Import Project="..\MyVersioning\Nortal.Utilities.AssemblyVersioning.targets" />
```

