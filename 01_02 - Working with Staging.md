> TLDR:
> * `git checkout`
> * `git reset HEAD`

make a change to a file
git status (not staged)
git checkout (discard changes in working directory)
git checkout index.html (edited file)
git checkout . (all files)

undo to revision two
git status
git add . (add to staging)
clear
git status

## `git checkout`
___
Discards all changes of a single document or all documents in a working directory

Essentially, using this is an undo with superpowers.
#### Do This:
* Make a change to your **index.html** file
* `git status`
* Make a change to your **about.html** file
* `git status`
* Now let's try out our new command on a single file. `git checkout index.html`.