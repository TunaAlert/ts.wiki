# Setting up
To install ts on your device, run `pastebin get ASbu8DXY programs/ts.lua`. To complete the setup, run `programs/ts.lua update`. You can confirm a successful installation by running `ts`.

# Commands
## ts install
Used to install programs. You may specify a repository to fetch the program one, or omit it to fetch from a configured repo. This command will also run a file in the startup folder if the program contains one. If more than one such file is specified, then the last specified one is run.
### Syntax
`ts install <program>` or\
`ts install <program> -github <owner> <repo> <branch>` or\
`ts install <program> -url <url>`

Here, program is a name matching the ts/\<program\>.yaml file in the specified or automatically chosen repository (see [The program.yaml files](.#The%20program.yaml%20files)). If no such file is discovered, the installation will fail.

If you want to specify a repo, use the values as they are used in the [ts config](.#ts%20config) command.

## ts remove
Used to remove programs. This will delete all files specified in the [program.yaml](.#The%20program.yaml%20files) file.
### Syntax
`ts remove <program>`

Here, program is a name matching the ts/\<program\>.yaml file. If no such file is discovered, no files will be deleted.

## ts list
Used to list installed programs and configured repositories.

### Syntax
`ts list` or\
`ts list programs` or\
`ts list repos`

If argument 2 is not set, then programs will be listed.

### Programs
The list of programs will print the program name (as used in ts install) and display name.

### Repos
The list of repositories will list the type and specific fields. For example, the output could look like this:
```
github: Owner/Repo/Branch
url: https://example.com/repository
```

## ts update
Used to fetch the latest version of ts. Analogous to `ts install ts`.

## ts upgrade
Used to update all installed programs. Analogous to running the `ts install <program>` command for each \<program\>.yaml in the ts/ folder.

## ts config
Used to configure ts.

### Syntax
`ts config add-repo <repo>` or\
`ts config remove-repo <repo>

Here, repo must match one of the following options:

#### Github
`-github <owner> <repo> <branch>`

To find the names for the owner, repo and branch fields, look at the github url. Any file in the Github repository will have a path that matches https[]()://github.com/\<owner\>/\<repo\>/blob/\<branch\>/\<file path\>

#### Url
`-url <url>`
Any file in this repo is accessible at \<url\>/\<file path\>. For example, this repo could be added with
`ts config repo-add -url https://raw.githubusercontent.com/TunaAlert/ts/refs/heads/main`. Make sure there is no slash at the end or the url may not resolve.

# The config.yaml file
This file can be found under the path *.data/ts/config.yaml*. This file stores the configured repositories.

## Structure
```yaml
repositories:
  - type: github
    owner: <owner name>
    repo: <repo name>
    branch: <branch name>
  - type: url
    url: <the url>
```
*repositories* is a list. Each entry needs to specify a type, either *github* or *url*. github entries must have the fields *owner*, *repo* and *branch*. url entries must specify a url. See [ts config](.#ts%20config).

If you host your own repo, note that ts will only try to fetch files that are referred to in a hosted program and .yaml files in the ts/ folder.

# The program.yaml files
These files can be found at ts/\<program\>.yaml, where program is a string that should match the regular expression `/^[a-zA-Z](?:.?[a-zA-Z0-9-_]+)*$/` (i.e. ftp, my-own-program_1.5x, I-_-I, etc). These files store important information about the program.
## Structure
```yaml
name: <The program display name>
description: <A short description>
version: <The version>
files:
  - <file>
dependencies:
  - program: <the program that is dependent on>
    version: <the minimum version>
```
*name* and *description* may contain whitespaces and special characters. Note that these special characters should match the data values of ComputerCraft, not Unicode.

*version* can be a number or a string that matches the regular expression `/^\d+(?\.\d+)*$/` (i.e. 1, 0.1, 12.1.144, etc.).

*files* is a list of strings. Each entry is a path to a file the program requires (i.e. *programs/ftp.lua*).

*dependencies* is a list of objects that contain a program and a version field. *program* is the name of the program that is being depended on as it is used in the ts install command. *version* is the minimum version required, also a string or number as the version field for this program.