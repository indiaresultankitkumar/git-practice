# My Git Commands

## Basics
- git init: starts a repo
- git status: shows what changed
- git add: puts files in the staging area
- git commit -m "msg": saves a snapshot

## GitHub
- git push: uploads commits
- git pull: fetch + merge
- git clone: downloads a repo

## Branches
- git switch -c name: create and switch
- git merge name: bring that branch into the one I'm on

## Undo
- git restore file: throws away my edits (cannot be undone)
- git restore --staged file: unstages but keeps edits
- git commit --amend: fixes the last commit (only before pushing)
- git revert ID: makes a new commit that cancels an old one
## Git Stash
- git stash: temporarily save changes
- git stash list: show saved stashes
- git stash pop: restore latest stash

## Git Clone
- git clone URL: download a repository

## Git Branch
- git branch: list branches
- git branch name: create a branch

## Git Switch
- git switch main: switch to main branch
- git switch -c feature: create and switch branch

## Git Merge
- git merge branch: merge another branch
- git merge --abort: cancel merge

## Git Stash
- git stash: save temporary changes
- git stash pop: restore changes

## Git Rebase
- git rebase main: reapply commits on main
- git rebase --abort: cancel rebase

## Git Tag
- git tag: list tags
- git tag v1.0: create a tag

## Git Fetch
- git fetch: download remote updates
- git fetch --all: fetch all remotes

## Git Pull
- git pull: fetch and integrate changes
- git pull --rebase: pull with rebase

## Git Cherry Pick
- git cherry-pick ID: apply a specific commit
- git cherry-pick --abort: cancel cherry-pick
