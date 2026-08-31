## Quitar del GIT el seguimiento sobre ese archivo(Untrack)
git rm --cached FILENAME

## Login
* git config --global --list
* git config --global user.name "Your Name"
* git config --global user.email java@gmail.com

## Sign Out
* git credential-manager erase
* git config --global --edit
* para guardar :wq para salir sin guardar :qa!

* GIT_ASKPASS= git -c credential.helper= push --set-upstream origin IDEAECDECMDCC-11


## Clone
* git branch <-- rama actual
* git clone <url> [directory]
* git clone --branch <branch name> <url> [directory]

## Create branches
git checkout -b nuevafuncionalidad

## Recreate from the last commit (Local)
git checkout -- .

## Replace master with branch1

* 1- git checkout branch1
* 2- git merge -s ours master
* 3- git checkout master
* 4- git merge branch1
* 5- git push --force origin master

## Change to another branches
git checkout [branch's name]

## Merge branches
git checkout master
git merge nuevafuncionalidad

## Merge current branch with master
first we need to do "git pull"
git merge origin/master

## Add to files in order to commit
git add . (path in this case "." for everything)

## Commit the changes files 
git commit -m "[label of commit]"

## Reverse commit 
git reset HEAD~

## Pull to especific branch
git pull origin [branch name]

## Push to especific bran
git push --set-upstream origin [branch's name]

## Tag version
git tag -a v1.0.0 -m "message"
git tag (for consult version)
git push --tags (to upload tags to repository)

## Compare branches
git diff --stat master nuevafuncionalidad

## Show the log of the changes
git log

## Show the files to commit
git status

## Show the branches 
git branch

## Force pull
git checkout HEAD^ file/to/overwrite
git pull

## Get changes from other branch
git checkout origin [branch name] [nombre_archivo]

## Split large csv file in smaller csv files
With Git Bash 
split myLargeFile.csv -l 10000 

## Increase buffer size
git config --global http.postBuffer 524288000
