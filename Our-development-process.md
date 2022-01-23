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

## Documentation in code
Documenting functions:
  * Explains what it does and any limitations it has
  * The params types, and what the params mean (sometimes it won't be clear or it's complicated)
  * What the function returns
As for in code documentation... to be honest, there doesn't need to be a lot of comments in code if variable names, custom types and class names are all clear. For instance `inventory.addItem(InventoryTypes.healthPot, 3)` is pretty self explanatory. But something like `i.addI(type.HP, 3)` is less clear. A good rule of thumb when you need to comment is when code you've written is as clear as it can be through good naming, but is doing a complicated process, comment what the process is and why it is being done.  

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
The next step is to create a Pull Request to get your branch reviewed!

## Pull requests!~
Pull requests are excellent as it allows others on the team to review each other work but also get familiarized with the process that happens a lot in work environments. Pull requests serve a couple purposes:
1. Review code and ensure it is up to standard.
2. Review that all the changes in a ticket (feature usually) met all the requirements or that a change actually fixes the bug.
3. An automated workflow runs a build process to ensure no complier error happens during the build phase.

Typically when a branch has a change there will be a notification to create a new pull request or you can go to the Code tab and click branches, then find your branch and click the `create pull request` button:

<a href="https://ibb.co/0KX5s72"><img src="https://i.ibb.co/gd7Y429/image.png" alt="image" border="0"></a>

!! need a good example of a PR when we have a non trivial one!!

To write a good pull request, add in how the review needs to make sure you code works in the game; for example, if someone worked on AI, the pull request should say something like: "All enemies have been updated to have the AI attached automatically, to test the reviewer will need to drag an enemy prefab into a scene, drag in the `wallCollisionAvoidanceSystem` and hook it up to the enemies `risk` variable until their AI script. They should follow the player as they move and avoid walls/move around walls". 

A pull request should also describe what has changed and what has been added, this can be fairly vague, you don't need to describe line by line the code changes in each file but a general explanation "Added in the images for character animation, adjusted their scale, and created the animations, animator and used a blend tree to animation the player during movement". 

Also if you need something to be put into a scene but couldn't because you were no designated to make scene changes, explain that process as well in the pull request.

## How to stop the bad bad conflicts from ever happening

Conflicts are evitable, but usually not that painful; typically it happens in `.cs` or code files when multiple are adding to enums, new functions, adjusting functions, etc. The biggest issues arises in scene files and are the hardest to fix; prefabs can get tricky but are way less problematic than scenes. However when deep into development so many things need to happen _in the scenes_. So one sure fire way to stop these kinds of conflicts is to edit in the scene as needed, take your work and making it into a prefab, then `git restore scene-name` before you commit your work. This way you've effectively changed nothing and no conflicts should happen but your prefabs will still be in the repo! 

Early there is a couple of ways to do it. We can specify in the .gitignore file to only choose certain scenes to track (its like reverse ignoring) or having out own scenes we are allowed to change and no one else can. In 306 I actually just added a scene to a `.gitexclude` file, this exclude certain local files from being tracked via git.

When we need to add in more to these scenes someone will be assigned and only they are allowed to changed it freely. This means we essentially "lock" scene changes to one person. And if anything has to be added, that you can't, please add that info into the pull request!
