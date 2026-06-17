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
*repositories* is a list. Each entry needs to specify a type, either *github* or *url*. github entries must have the fields *owner*, *repo* and *branch*. url entries must specify a url.

### Github
To find the names for the owner, repo and branch fields, look at the github url. Any file will have a path that matches https[]()://github.com/\<owner\>/\<repo\>/blob/\<branch\>/\<file path\>

### Url
Url entries offer support for hosting anywhere on the web. Any file that you host must be accessible at \<url\>/\<file path\>. ts will only try to fetch files that are refered to in a hosted program and .yaml files in the ts/ folder.