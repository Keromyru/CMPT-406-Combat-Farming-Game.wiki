# Git guide and Git Process

## Like bash but use windows?
I really adore [cmder]( https://cmder.net/) which is not a bash shell but it uses cmder.exe and powershell to allow for all the bash commands to be used and function as intended AND it also has git included (it is missing `man` commands but otherwise its nice) and I think [git bash](https://www.atlassian.com/git/tutorials/git-bash#:~:text=What%20is%20Git%20Bash%3F,operating%20system%20through%20written%20commands.) is also an option. I personally prefer utilizing git in the command line because it gives a lot of info.

## Setting up SSH keys
The command to generate the keys are: `ssh-keygen -t rsa -C "your_email@example.com"`; it will ask for a passphrase but you can leave it blank if you so choose. Note: I found the file name (denoted by the `-f` flag) needs to be `id_rsa` for Git to recognize it as the keys it needs to use (though I did need to setup dual keys on my work laptop so if you need help with that let me know). ([More info here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent))
This will create a `id_rsa` and `id_rsa.pub` files
* The private key, `id_rsa` needs to be in a `.ssh` folder, typically located `C:\Users\myname\.ssh`
* The public key, `id_rsa.pub` needs to be pasted into github; this is done by going into your github profile, then SSH and GHG keys in the sidebar, then hit the add new SSH key, you can add a title and then paste the contents of the `is_rsa` key into it.

## Using Github for the first time 
If you have setup git for the first time you may need to tell git who you are and how for it to handle `pull` and `push` commands. It looks like:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7YRNH26/setting-up-git-things.png" alt="setting-up-git-things" border="0"></a>

Note this needs to match whatever it is in github.
It may also ask you how to handle pull/push, and offers suggestions with their commands, and I typically set it to be a `merge` (which I think git suggests when this comes up). This way when doing a `git pull` or something like `git pull origin develop` will automatically try to merge it into your branch. Same with `git push` or `git push origin remote-branch-name` will merge your current branches changes into another. It should look like:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1rG4qDz/how-should-git-pull-work.png" alt="how-should-git-pull-work" border="0"></a>

## Tips, tricks and QoLs
* `git diff` is an amazing command to use _before_ adding files for a commit; it shows the difference in each file which is good for code files so you can see what you've changed and if there is anything that should or shouldn't be in the file. Less useful for other non-code assets but in some situations can be!
* `git stash` is a useful command to stash changes you aren't ready to commit but you want to swap to a different branch; I use this when reviewing pull requests a lot. This essentially holds onto your changes as a WIP on whichever branch you stash, not commits needed!
  * `git stash list` shows the stash and each is labeled with a `stash@{0}` zero being the index in the stash and some detail on which branch it is associated with. 
  *  `git stash apply` applies the most recent stash (so `stash@{0}`).
  *  `git stash apply stash@{3}` applies the fourth indexed stash (can be any index that exists).
  *  `git stash pop stash@{stash-index}` applies then deletes that stash from the list.
  *  `git stash clear` removes all stashes in the list.
  *  `git stash drop stash@{stash-index}` removes the stash at the specified index.
* Creating branches locally (creating branches in the repo are in the process guide) can be done several ways, and I usually do this when I either botch my current branch for whatever reason, or want to experiment. Note that branches created locally do not have a branch associated in the remote repo. 
  * `git branch a-branch-name` makes a new branch from whichever branch you currently have checked out, with the new provided name; will either be master or if you want to branch off some work you’ve done that isn’t merged into master you can branch off that branch instead.
  * `git branch` lists all local branches.
  * `git checkout feature-enemy-animations` checkouts out the branch `feature-enemy-animations` and lets you make changes to that branch.
  * `git checkout -b a-new-branch-name-here` creates and checkouts the new branch called `a-new-branch-name-here`. 
* When creating new files and folders, or moving files and folders do that in the Unity Editor's file structure, this way Unity can help ensure links to other components and meta files are updated correctly.
* VScode extensions I highly recommend:

<a href="https://ibb.co/0Z66Nyz"><img src="https://i.ibb.co/jGQQKkj/conflicts-in-vscode.png" alt="conflicts-in-vscode" border="0"></a><a href="https://imgbb.com/"><img src="https://i.ibb.co/CJDgHst/vscodeextensions.png" alt="vscodeextensions" border="0"></a>

As for other IDE's anything that can better integrate with Unity is always a plus. I also like having the gitLens as you can see who wrote/changed lines of code and the commit associated with it.  

More specific tips and tricks are in the Workflow & Processes guide!