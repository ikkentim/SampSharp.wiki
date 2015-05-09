- [Introduction](introduction)
- [Folder Structure](folder-structure)

Introduction
------------
This chapter is contains a few tips and tricks for setting up your development environment. We assume you are running windows, you have already installed [Visual Studio](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx), the [NuGet package repository](package-manager), [the SA-MP server, Mono and SampSharp](http://sampsharp.timpotze.nl/installation).

Folder Structure
----------------
To keep everything organised, it's useful to have a good folder structure. We will shortly discuss a simple but effective way to keep your server directory from cluttering.

Create a folder(e.g. `YourGamemode`) and create two folders `env` (testing environment) and `src` (source code) inside it. Copy your server files into the `env` folder. Using Visual Studio, create a new solution inside the `src` folder:
1. Inside Visual Studio click on `File > New > Project`... .
1. In the tree on the left select `Templates > Visual C#`. Then select `Class Library` in the middle column.
1. Name your project and uncheck `Create directory for solution`.
1. Click on `Browse...` and select the `src` folder inside your development folder.
1. Click on `OK`

Your folder structure should start looking like this:
```
YourGamemode/
    env/
        plugins/
            SampSharp.dll
            ...
        mono/
            ...
        filterscripts/
            empty.amx
            ...
        gamemodes/
            empty.amx
            ...
        gamemode/
            SampSharp.GameMode.dll
            YourGamemode.dll
            YourGamemode.dll.mdb
        samp-server.exe
        ...
    src/
        YourGamemode/
            YourGamemode.csproj
            GameMode.cs
            ...
        YourGamemode.sln
```

*This guide is incomplete*