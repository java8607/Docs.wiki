## Quitar del GIT el seguimiento sobre ese archivo(Untrack)
git rm --cached FILENAME

## Login
git config --global user.name "Your Name"
git config --global user.email java@gmail.com

## Create branches
git checkout -b nuevafuncionalidad

## Merge branches
git checkout master

git merge nuevafuncionalidad

## Pull to especific branch
git pull origin sprint6

## Push to especific branch
git push --set-upstream origin sprint5

## Compare branches
git diff --stat master nuevafuncionalidad

## Link local with project GitHub exist

git remote add origin https://github.com/XXXXX/XXX.git