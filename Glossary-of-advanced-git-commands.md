## A classic git push
`$ git add xxxx/xxxxx/xxx`-> to add a specific file to the commit or `$ git add .` -> to add all files to commit

`$ git commit -m "commit message"`-> naming the commit for future reference

fix errors in CI/CD pipeline if there are some

`$ git push` -> pushes the commit, if it passes CI/CD 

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

## Mirroring -by RLhoussaine
1. On your repo, go to : /settings/repository/ 
2. Then find the 'Mirroring repositories' pannel
3. Add new mirror (target repo -> you do the mirror from your source to a blank initiated target repo)
4. Copy the https clone link from you target branch for the "Git repository URL" field (ex : https://gitlab-dpr.acrist-services.com/S3/OLCI/s3olci.git)
5. Username is the target used username (ex: romain.lhoussaine)
6. Password is a created token from your user preferences (go to : https://gitlab.eopf.copernicus.eu/-/profile/preferences)
7. Tick "Keep divergent refs"
8. Be aware that the target main should be unprotected.
9. you might have to press the refresh button to make it work the first time.
