# Welcome to the ts wiki!
## What is ts?
ts is a package manager for CraftOS, the system used in the ComputerCraft Minecraft mod.
For a usage guide, check out the [readme](https://github.com/TunaAlert/ts/blob/main/README.md) file or the [[ts]] page.

## Repositories
ts offers configuration to add a number of repositories, from which programs can be downloaded. When an install command is issued without a repository being specified, ts will search the configured repositories for the program. If more than one repository contains a program with the given name, ts will use the one that was added to the config first. As of version 1.0 there is no dedicated command to reorder the repository list. You can remove and re-add repositories to move them to the bottom of the list, or edit the [[config.yaml|ts#the-configyaml-file]] file.

## This repo
This repository contains a selection of programs I wrote for CraftOS that you can easily install using ts. You can
also write and host your own software that can be installed using the ts command.

## Your repo
If you want to host your own software and make it installable through ts, there are a few conditions that need to be met.
These conditions are the same both on github and on other hosts. Using Github allows a few additional features but nothing
groundbreaking.

### Files
ts will only try to fetch files that you refer to in your programs and .yaml files in the ts/ folder. Make sure that these files can be loaded via a http GET request. Consider that these files will be loaded onto the ComputerCraft device as-is, so special characters may break.

### Dependencies
Ideally, your programs should only depend on software in this repository or in your own, otherwise the user may not be able to install the program as the dependency might not be fetched. If you do depend on 3rd party software, you should document it in your repository so that users can easily find the 3rd party dependency and add it to their repository list.

### Soft Dependencies
As of version 1.0 there is no way to declare a soft dependency. However, you can softly depend on a program by checking if the require was successful. I.e, you can write code that looks like this:
```lua
local json = require("programs/api/json")
local variable = {"default value"}
if json then
    variable = json.load("/path/to/cool/file.json")
end
```

### The program.yaml file
For every program in your repo there must exist a ts/\<program\>.yaml file, where \<program\> is the name of your program as it will be referred to in the ts install command. The name should ideally not use whitespaces. Read more at [[program.yaml|ts#the-programyaml-files]]

## Programs
A number of ts compatible programs are hosted in this repo. Feel free to install, use, modify and distribute them. If you do modify and/or distribute them, make sure to follow the conditions stated in the [license](https://github.com/TunaAlert/ts/blob/main/LICENSE).

Here is a quick overview over the programs and what they do:

### DMail
The DMail program offers a user interface to send simple messages with file attachments between devices. It does so by sending files via the ftp program to a central server. The other device then fetches these files and they are deleted from the server. In an unmodified environment, each device only fetches messages that are addressed to it. The address is the computers ID.

### Ftp
The ftp program can be used to send files between clients and servers.

### JSON
The JSON library offers implementation for generating and parsing JSON strings and files.

### NFT
**NOTHING TO DO WITH CRYPROCURRENCY**
Here, NFT stands for *Nitrogen Fingers Text*, a file format supported by ComputerCraft. The NFT program can be used to display these images
and clean them up if they're pulled from pastebin since that usually messes them up a bit. If you want to create your own images, check out my [GIMP plugin](https://github.com/TunaAlert/Gimp-Plugins/tree/main/file_nft).

### YAML
The YAML library offers implementation for generating and parsing YAML strings and files.