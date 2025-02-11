Basic commands, such as `git add` `git commit -m`.., will not be covered in this documents, as they are used so often and become muscle memory. Meanwhile, the less frequently used, git commands that often satisfy a niche should be written in this glossary, and saved for future use.

## Tagging
`$ git fetch --tags` or `$ git pull` -> retrieve tags from remote

`$ git pull <remote> <tag>` -> download most recent changes of tag

`$ git tag -l` -> get list of possible tags

`$ git checkout -b <tag> ` -> get list of possible tags


## Merging tutorial
It usually starts with a git pull, or any other command that may trigger a merge

`$ git pull origin develop`

fix merge with merge editor (like vscode)

`$ git add` and `$ git commit` new changes

`$ git merge` or `$ git merge --abort`


## Managing remotes
Useful for pushing files to multiple locations

view remotes `$ git remote -v`

add remote `$ git remote add <remote-name> <remote-url>`
