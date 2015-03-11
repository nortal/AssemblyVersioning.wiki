# How it works

Versioning info is to be stored within assemblies using standard attributes present in .Net Framework: `FileVersionAttribute`, `InformationalVersionAttribute` and `ConfigurationAttribute`. Hence, versioning info added by this tool does not require any dlls to be deployed with your application. Everything happens at build-time - a bit of extra code is generated which is included in build and included in target assembly.

## Requirements
Provided you have already installed the tool to your target project, you are typically set to go.

In case of problems the underlying requirements are:
* .Net Framework 4.0+ should be installed
* Properties/AssemblyInfo.cs should exist and contain AssemblyVersion information (this is so by default in Visual Studio projects)
* Properties/Nortal.Utilities.AssemblyVersioning.MsBuildTask.props files should be present (it is created automatically by nuget installer).

## Process on build
Nuget installer adds a MSBuild target file to hook to build process and generates some extra code on each build.
Steps performed:
* looks up what to generate from Properties/Nortal.Utilities.AssemblyVersioning.MsBuildTask.props
* reads base version information from AssemblyVersion.cs
* generates the extra code file AssemblyInformationalVersion.gen.cs with extra versioning information
* includes the generated file on build
* removes the generated file from project after build

For transparency the generated file is not deleted during build process but retained in Properties folder. It can be examined to verify generated information or for troubleshooting. This file can safely be ignored for version control or deleted at will.