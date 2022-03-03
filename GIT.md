### COMMIT
`git commit --ammend` = fixing mistakes in last commit

`.gitignore` = Ignore files tracking - www.gitignore.io << Web with templates

### LOG
`git log` = commit's log

`git log --one-line` = view line by line

### BRANCH
`git branch "new-branch"` = Create new branch

`git branch` = list branches

`git branch -r` = list remote branches

`git branch -M <new-name-branch>` = rename branch

### SWITCH

`git switch` = switch branches

`git switch -c` = create and switch branch

`git switch <remote-branch-name>` = create a new local branch from the remote branch of the same name

`git switch -d` = delete branch

`git switch -D` = force delete branch

`git switch -m` = move/rename branch

`git switch -v` = view more details/information from branches

`git switch -` = return to previous branch

### MERGE
`git merge branch`

### DIFF
`git diff HEAD` = list all changes in teh working tree since your las commit

`git diff` = Compares staging areas and working dir

`git diff --staged` | `git diff --cached` = Will list the changes between the staging area and our last commit

`git diff branch1...(or space)branch2` = Compare branches

`git diff commit1...commit2` = compare commits

`git diff HEAD HEAD~1` = compare current to previous commits (1 is number of previous commit)

### RESTORE
`git restore --staged <filename>` = remove a specific file from the staging area

`git restore --stagged .` = remove all the files that are currently staged.

### STASH
`git stash` = save changes that are you not yet ready to commit. Alias for `git stash save`

`git stash pop` = remove the most recently stashed changes in you stash

`git stash apply` = apply whatever is stashed away without removing it from the stash. Example: multiple branches

`git stash list` = list different stash

`git stash apply stash@{2}` = apply specific stash

`git stahs drop stash@{2}` = delete particular stash

`git stash clear` = clear all stashes

### CHECKOUT
`git checkout "namebranch"` = change branch

`git checkout <commit-hash>` = detached HEAD and move to specific commit (hash): You are in 'detached HEAD' state. You can look around, make experimental changes and commit them, and you can discard any commits you make in this state without impacting any branches by switching back to a branch.

For example, we can run git checkout "hash", then copy that code to other place or create a new branch from this commit.

`git checkout HEAD~1` = refers to the commit before HEAD(parent)

`git checkout HEAD~2` = refers to 2 commits before HEAD(grandparent)

`git checkout HEAD <file>` or `git checkout -- <file>`= refers to last commit in file

### RESTORE
[Official Doc - git restore](https://git-scm.com/docs/git-restore)

`git restore <file>` = Restore the file to the contents in the HEAD. NOTE: The above commando is not "undoable". If you have uncommited changes in the file, they will be LOST!

`git restore --source HEAD~1 <file>` = Restore the contents of file to its state from the commit prior to HEAD.

`git restore --staged <file>` = Remove file from staging area

### RESET
[Official Doc - git reset](https://git-scm.com/docs/git-reset)

`git reset <commit-hash>` = reset the repo back to a specific commit. The commits are gone.

`git reset --hard HEAD~1` or `git reset --hard <commit>` = delete the last commit and associated changes.

If you want to reverse some commit that you havent's shared with others, use reset and no one will ever know!

### REVERT
[Official Doc - git revert](https://git-scm.com/docs/git-revert)

`git revert <commit-hash>` = create a brand new commit which reverses/undos the changes from a commit.

If you want to reverse some commits that other people already have on theri machines, you should use revert.

### CLONE
[Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

`git clone <url>` = To clone a repo

### CONFIG

`git config --global user.name "My Name"`

`git config --global user.email myemail@gmall.com`

### REMOTE

`git remote -v` = list remotes repositories

`git remote add <name> <url>` = Add a new remote

`git remote rename <old> <new>` = Rename remote

`git remote remove <name>` = Remove remote

### PUSH

`git push <remote> <branch>` = Push to Github

`git push <remote> <local-branch>:<remote-branch>` = Push our local branch up to a different remote branch

`git push -u origin master` = set the upstream of the local master branch. Then you can use only `git push`

### FETCH
 
`git fetch <remote>` = fetches branches and history from a specific remote repository. It only updates remote tracking branches.

`git fetch origin` = fetch all changes from the origin remote repository

### PULL

git pull = git fetch + git merge

`git pull <remote> <branch>` = retrieve changes from a remote repository

`git pull` = assumes remote will default to origin, branch will default to whatever tracking connection is configured for your current branch.

### REBASE

[Rebasing:](https://git-scm.com/docs/git-rebase)
There are two main ways to use the git rebase command: as an alternative to merging, as a cleanup tool.

`git rebase <branch-name>` = run into own branch, never run into master

`git rebase -i HEAD~4` = will enter the interactive mode, which allow us to edit commits, add files, drop commits, etc. Note that we need to specify how far back we want to rewrite commits.

options in interactive mode:

`pick` use commit

`reword` use commit, but edit the commit message

`edit` use commit, but stop for amending

`fixup` use commit contents but meld it into previous

`drop` remove commit

 ### TAG

[GIT TAG](https://git-scm.com/book/es/v2/Fundamentos-de-Git-Etiquetado)

`git tag` = list tags

`git tag <tag-name>` = add simple tag

`git tag -a` = additional comments

`git push --tags` = push all tags