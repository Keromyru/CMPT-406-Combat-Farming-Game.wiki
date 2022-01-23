# Git guide and Git Process

## Like bash but use windows?
I really adore [cmder]( https://cmder.net/) which is not a bash shell but it uses cmder.exe and powershell to allow for all the bash commands to be used and function as intended AND it also has git included (it is missing `man` commands but otherwise its nice) and I think [git bash](https://www.atlassian.com/git/tutorials/git-bash#:~:text=What%20is%20Git%20Bash%3F,operating%20system%20through%20written%20commands.) is also an option. I personally prefer utilizing git in the command line because it gives a lot of info.

## Setting up SSH keys
The command to generate the keys are: `ssh-keygen -o -a 100 -t ed25519 -f id-rsa`; it will ask for a passphrase but you can leave it blank if you so choose. Note: I found the file name (denoted by the `-f` flag) needs to be `id_rsa` for Git to recognize it as the keys it needs to use (though I did need to setup dual keys on my work laptop so if you need help with that let me know).
This will create a `id_rsa` and `id_rsa.pub` files
* The private key, `id_rsa` needs to be in a `.ssh` folder, typically located `C:\Users\myname\.ssh`
* The public key, `id_rsa.pub` needs to be pasted into github; this is done by going into your github profile, then SSH and GHG keys in the sidebar, then hit the add new SSH key, you can add a title and then paste the contents of the `is_rsa` key into it.

## Using Github for the first time 
If you have setup git for the first time you may need to tell git who you are and how for it to handle `pull` and `push` commands. It looks like:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7YRNH26/setting-up-git-things.png" alt="setting-up-git-things" border="0"></a>

Note this needs to match whatever it is in github.
It may also ask you how to handle pull/push, and offers suggestions with their commands, and I typically set it to be a `merge` (which I think git suggests when this comes up). This way when doing a `git pull` or something like `git pull origin develop` will automatically try to merge it into your branch. Same with `git push` or `git push origin remote-branch-name` will merge your current branches changes into another. It should look like:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1rG4qDz/how-should-git-pull-work.png" alt="how-should-git-pull-work" border="0"></a>

### Cloning the repo 
Cloning can't be done via HTTPS and SSH is the easiest way when in the repo, looking at the Code tab you can click the Code button and see the repo identifier under clone -> SSH (different repo in the image obvs):

<a href="https://ibb.co/k5WRQ0L"><img src="https://i.ibb.co/DzSx5kB/main-view-with-cloning.png" alt="main-view-with-cloning" border="0"></a>

## The Branch bois
Two main, protected branches are currently in the repository; `master` and `develop`.
* `develop` will be our primary branch during the development cycle.  
* `master` will be used to have the most recent, stable builds of the game. This will likely be just for the tech lead to worry about.
When you want to create a new branch, you can do it through Github 

## Handling conflicts when they happen, despite our best efforts
* IDE's are based on personal preference but I like VScode because of the multitude of plugins and the interface for dealing with git commit conflicts, this is how it looks in vscode:
 
<a href="https://ibb.co/0Z66Nyz"><img src="https://i.ibb.co/jGQQKkj/conflicts-in-vscode.png" alt="conflicts-in-vscode" border="0"></a>

  * There are options to above each conflict, `HEAD` is whatever has been changed on your branch and the bottom change usually labelled incoming change is from wherever you are merging the changes from (note this normally happens updating your in progress/WIP branch with changes from others merged onto the Develop branch). When looking at a `.code` files typically if multiple people are adding to it you will likely keep both changes, and ensure it still functions, syntax still looks correct, etc., some other files it is trickier (like scene files and prefabs) but we can tackle that if (and likely when) it happens.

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
* VScode extensions I highly recommend:

<a href="https://ibb.co/0Z66Nyz"><img src="https://i.ibb.co/jGQQKkj/conflicts-in-vscode.png" alt="conflicts-in-vscode" border="0"></a><a href="https://imgbb.com/"><img src="https://i.ibb.co/CJDgHst/vscodeextensions.png" alt="vscodeextensions" border="0"></a>

As for other IDE's anything that can better integrate with Unity is always a plus. I also like having the gitLens as you can see who wrote/changed lines of code and the commit associated with it.  

More specific tips and tricks are in the Workflow & Processes guide!