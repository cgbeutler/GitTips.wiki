## Intro
[GitFlow](http://danielkummer.github.io/git-flow-cheatsheet/) is a common way to use git. That is what we are using. It involves having two main branches:
* master
* develop

`master` is for stable versions. When you have a stable version, one person (probly me) will be in charge of merging that to `master`.

`develop` is for combining your development chunks together on. Generally, this is also done by one person. They will take your branch and merge it in.

From `develop` you will make new branches to work on. We generally call these `feature`s and name them `feature/whatever`. We have been bad about names, but that is what gitflow officially would take.

ok, enough intro, here is a flow for you:

## The Steps

### Starting with no current outlying changes

`git status` should read that you have no change

`git checkout develop` to make sure you are on `develop`

`git pull` to get the latest changes

`git checkout -b [feature/name]` to make a new branch named `[feature/name]` NOTE: branch name must be unique

--- do some work ---

`git add -A` to add all your changes or `git add [file] [file] ...` to add individual files `git reset HEAD [file]` will "un-add" them before you commit

`git status` to see what you are going to be committing (always one good last little check)

`git commit -m "message"` commit with the message `message`

`git status` at this point you should have no outstanding changes

`git checkout develop` to get develop

`git pull` to get latest changes into develop

`git checkout [your branch name]` to go back to your branch

`git merge develop` to merge develop into your branch

`git status` there should be no files listed. **If there are see merge section to get guidance on resolution**

--- test that the merge was successful. If not, fix changes, commit them, and then move on once `git status` is clean again ---

`git push -u origin my_branch` to push your branch up to the remote server

--- Tell the person in charge of develop to merge your branch into it ---

`git checkout develop` to go back to develop and start all over. Remember to pull, though!




### Merging

