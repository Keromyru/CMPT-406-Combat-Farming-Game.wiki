# Our development process

## Cloning the repo 
Cloning can't be done via HTTPS and SSH is the easiest way when in the repo, looking at the Code tab you can click the Code button and see the repo identifier under clone -> SSH (different repo in the image obvs):

<a href="https://ibb.co/k5WRQ0L"><img src="https://i.ibb.co/DzSx5kB/main-view-with-cloning.png" alt="main-view-with-cloning" border="0"></a>

## The Primary Branches
Two main, protected branches are currently in the repository; `master` and `develop`.
* `develop` will be our primary branch during the development cycle; when creating a new branch to work on a new feature, bug, etc. you will want to branch off develop, this will be kept up to date with everyone's changes. 
* `master` will be used to have the most recent, stable builds of the game. This will likely be just for the tech lead to worry about and will only be updated when a full build needs to be created.

## Creating a new branch from Github
When you want to create a new branch, you can do it through Github by:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/x76gGkQ/image.png" alt="image" border="0"></a>

When working on an issue, try to name it something concise but specific something like: (NOTE FOR TK/JOSH, if we use jira I think we can have ticket numbers and use those in the branch names/commits).

<a href="https://imgbb.com/"><img src="https://i.ibb.co/b3jD9PZ/image.png" alt="image" border="0"></a>

After clicking the button under the text field it will create the branch from develop (note: you will have to ensure you choose to branch from develop instead of master, but if you accidentally do branch from master you can always merge develop into your newly created branch). To be able to start local development on this new branch you'll have to go to your terminal of choice and use this command:
`git fetch origin enemy-turnip-animations && git checkout enemy-turnip-animations`. This command fetches the reference of that branch from origin, our repository and creates a local version for you. The `&&` means another command after the first completes and will checkout the newly created branch. Also note that any changes locally _will not appear_ in the github repository until they are committed and then `push`ed up to the repo. Also note that if you accidentally botched something, or want to completely start over (without using git revert) you can do so without worrying anything mucked up has made it into the repo. 

## Committing your work
Once you start working, I recommend trying to do things in workable committable chunks. For example if I was working on player movement and I had the inputs correctly moving the player (but nothing else, no animations, etc.) I would commit that section of working code so anything I do I know I have a working commit I can revert to. This process for committing should become ingrained, it helps a lot. 
  1. Do a `git status` to check all the files you have changed are indeed ones you want to change; something I do is leave output/print/error catching statements in various code files, so you will want to ensure they are removed.  
  2. Do a `git diff` or if you have added a bunch of art/textures/sounds instead you can do a `git diff -file-name-here` so that you don't have to look at newly added art/textures/sounds/library packs random assortment of file data and look at one file at a time, this step is important for prefabs, and .cs files, and check that the changes you've made are expected and look correct.
  3. Do a `git add .` if you to add _all_ the files for commit, note you can do `git add fileandpath-name-here` to add in ones you know you want in this commit or if you want to do a `git diff` with all the files you changed that need a look over. 
    3a. If there is a file you do not want to add to the commit, you can do a `git restore fileandpath-name-to-be-restored` and it will remove your changes from that file. This sometimes happen with IDE's adding in random nonsense or new files that do not need to be there (and probably should be in the `.gitignore` file.
    3b. It is important to note that, you do not want to leave files that have been changes in the staging area (these appear red when doing a git status), either it should be committed or restored. Especially if you are going to be moving onto a new branch for a new feature/bug/etc. 
  4. Once you have files added/restored and ready for commit, do either `git commit` which will bring up vi or nano (depends on environment and settings) to type in a commit but I GREATLY prefer `git commit -m "helpful message like, I worked on adding in the enemy turnip animations, this has no been hooked up to the animator controller so some variables may need to be tweaked in the blend tree as needed"`.
  5. Before pushing your changes do a `git pull origin develop` to merge any new changes from the develop branch (which could have been updated with new changes) and ensure your changes still function correctly and no conflicts happen. However if conflicts to happen well this next section should help: 

### Handling conflicts when they happen, despite our best efforts
First things first, when your `git pull origin develop` has conflicts it will say which files are in conflict. While IDE's are based on personal preference but I like VScode because of the multitude of extensions and the interface for dealing with git commit conflicts, this is how a conflict looks in vscode:
 
<a href="https://ibb.co/0Z66Nyz"><img src="https://i.ibb.co/jGQQKkj/conflicts-in-vscode.png" alt="conflicts-in-vscode" border="0"></a>

  Note that these changes can be also viewed side-by-side to get a better picture of what has changed _where_. 

  There are options to above each conflict, `HEAD` is whatever has been changed on your branch and the bottom change usually labelled incoming change is from wherever you are merging the changes from (note this normally happens updating your in progress/WIP branch with changes from others merged onto the Develop branch). When looking at a `.code` files typically if multiple people are adding to it you will likely keep both changes, and ensure it still functions, syntax still looks correct, etc., some other files it is trickier, like prefabs.

There is a file under the folder `.vscode` that hides most file types when working with unity: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/N3f8kdc/image.png" alt="image" border="0"></a>

The `settings.json` file has boolean values that tell it to hide certain file types so when navigating through the files and folders in vscode we aren't swamped with `.unity` `.meta` and `.prefab` files; however in the case of dealing with a conflict, we need to see those files (and honestly I never want to try to handle a merge conflict in nano or vi). To change what vscode hides you can edit the file, I prefer `nano`; to do this do a `nano settings.json` or use whatever text editor of your choice.

<a href="https://ibb.co/Jxb83cc"><img src="https://i.ibb.co/B47vnff/image.png" alt="image" border="0"></a>

Everything here is hidden, we can `.prefab` to `true` and it will allow it to be visible in vscode. Note that as far as I can tell `.prefab` files are similar to YAML files, I don't have a good example of a conflict in a prefab but when it happens we can update it here. 

* Once the conflict appears resolved, we need to do a `git status` we usually have to add in the files we want to change. Add in all the files that were in conflict.
  * NOTE at this point you should `git restore .vscode/settings.json` if you edited it to see one of Unity's file types. 
* Once the files have been added we need to commit the changes. You can do either `git commit` and vi during merge conflicts like this will automatically set the commit message to be something along the lines of merged branch name, etc. (note `:wq` in vi will save the commit message and close itself) or you can do a specific message like `git commit -m "merged develop and fixed conflicts  in -named files here with their changes-". Now back on track!

### Pushing changes and Pull Requests

Once you have everything committed, merged in develop and fixed in any conflicts, it is time to push. 
* Pushing is easy if you created the branch in github first, and `fetch`ed the branch. A simple `git push` (or the more verbose `git push origin branch-name`) will push up the changes to the correct branch in github.
  * If you created a branch locally, likely no remote tracking and want to push it to a branch in the repo, you can do a `git branch --set-upstream local_branch_name origin/whichever-branch-you-want-to-connect`, this sets up your local branch to push/pull from that specific branch in the repo, it feels a tad clunky but has its uses. After the upstream is set you can do a `git push`.
  * Or you can `git push --set-upstream origin the-same-branch-name-locally` note it is important to have the branch name match what you have locally, if not whacky things can happen (though nothing terrible).

## Pull requests!~



## How to stop the bad bad conflicts from ever happening

