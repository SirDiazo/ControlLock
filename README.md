# ControlLock
Enter text into text fields without passing commands to KSP.

Licensed as per the Unlicense, with specific permission to bundle in your own mod. See forum thread on how to do this.

http://forum.kerbalspaceprogram.com/threads/108561-0-90-%28Jan25-15%29-Control-Lock-Input-text-into-text-fields-without-issuing-commands-to-your-vessel

## Building

ControlLock can be built with Mono/xbuild against a local Kerbal Space Program install:

```
xbuild /p:Configuration=Release /p:KSPDIR=/path/to/KSP ControlLock.sln
```

If you keep the KSP managed assemblies somewhere else, pass that directory directly:

```
xbuild /p:Configuration=Release /p:KSPManagedDir=/path/to/Managed ControlLock.sln
```
