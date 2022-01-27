# Our development process
I prefer using Git via a terminal of some sort instead of a GUI, I find terminals are more powerful and usually more clear what is happening with a branch, though as my partner pointed out once, you have to know what commands you want to do, so counter point there! This is following what it will look like using Git via Github and a terminal.

## Cloning the repo 
Cloning can't be done via HTTPS anymore (I found out the hard way) thus SSH is the easiest way when in the repo, looking at the Code tab you can click the Code button and see the repo identifier under clone -> SSH (different repo in the image obvs):

<a href="https://ibb.co/k5WRQ0L"><img src="https://i.ibb.co/DzSx5kB/main-view-with-cloning.png" alt="main-view-with-cloning" border="0"></a>

## The Primary Branches
Two main, protected branches are currently in the repository; `master` and `develop`.
* `develop` will be our primary branch during the development cycle; when creating a new branch to work on a new feature, bug, etc. you will want to branch off develop, this will be kept up to date with everyone's changes. 
* `master` will be used to have the most recent, stable builds of the game. This will likely be just for the tech lead to worry about and will only be updated when a full build needs to be created.
Note because `master` is the default branch, pull requests and creating branches will default off that branch, you can change this by clicking `develop` instead when doing PR creation and creating new branches. 

## Creating a new branch from Github
When you want to create a new branch, you can do it through Github by:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/x76gGkQ/image.png" alt="image" border="0"></a>

When working on an issue, try to name it something concise but specific something like: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/b3jD9PZ/image.png" alt="image" border="0"></a>

(NOTE FOR TK/JOSH, if we use jira I think we can have ticket numbers and use those in the branch names/commits if we want).

After clicking the button under the text field it will create the branch from develop (note: you will have to ensure you choose to branch from develop instead of master, but if you accidentally do branch from master you can always merge develop into your newly created branch). To be able to start local development on this new branch you'll have to go to your terminal of choice and use this command:
`git fetch origin enemy-turnip-animations && git checkout enemy-turnip-animations`. This command fetches the reference of that branch from origin, our repository and creates a local version for you. The `&&` means another command after the first completes and will checkout the newly created branch. Also note that any changes locally _will not appear_ in the github repository until they are committed and then `push`ed up to the repo. Also note that if you accidentally botched something, or want to completely start over (without using `git revert` or _can't_ use `git revert`) you can do so without worrying anything mucked up has made it into the repo. 
Also note that forcing a branch deletion no matter what has been mucked up can be done with: `git branch -D enemy-turnip-animations`, normally the option to delete a branch is `-d` but `-D` will force a branch delete. 

## Documentation in code
Documenting functions:
  * Explains what it does and any limitations/caveats it has.
  * The params types, and what the params mean (sometimes it won't be clear, it's complicated or its a generic typing that can be anything).
  * What the function returns.
As for in code documentation... to be honest, there doesn't need to be a lot of comments in code if variable names, custom types and class names are all clear. For instance `inventory.addItem(InventoryTypes.healthPot, 3)` is pretty self explanatory. But something like `i.addI(type.HP, 3)` is less clear. A good rule of thumb when you need to comment is when code you've written is as clear as it can be through good naming, but is doing a complicated process, comment what the process is and why it is being done.

## HOW TO AVOID CONFLICTS and how to fix them when they happen
The most conflicts will likely happen in `.cs` files as everyone is editing them, however these files are easy to handle when conflicts happens as it is usually some new comments, minor edits, or you and other dev both added in changes to that both need to exist in the same file and is usually a obvious fix/resolution. The less obvious are prefabs. These are `.yaml` files that describe to Unity their properties and other associated files and attributes, whether that is scripts, audio, UI comps, etc. 

<a href="https://ibb.co/KwY5Fzh"><img src="https://i.ibb.co/xHy2J8L/image.png" alt="image" border="0"></a>

One way that conflicts happen is the attribute values change, though when inspecting this is obvious and can easily be updated to the new values (or yours if you changed it). The more complicated changes happen if _multiple_ people worked on it or rearranged the order of comps in the Unity editor has this changes the `.yaml` file and compounded with changes to other aspects of the prefab, things can go really whacky really fast. Note that if you have just created the prefab and are working on it locally, changing it is fine, it has not made it into the repo and no one else can introduce conflicts, but I recommend not messing with the order of the components; this usually just ends up in pain. Editing a `.prefab` file, without messing with order, usually results in conflicts but works out in the end with the exception two people have added something to the `.prefab`. 

When two people have added a new component to a prefab Git assumes that the, let say newly added 7th component is supposed to be the same component and they need to be merged _together_; obviously this is incorrect as individuals changes are likely distinct and not related. To fix this the basic steps are:
* In vscode you can look at the diff between your changes and incoming changes. 
* Identify the major source of the conflict, in the image above the area will likely start with a unity editor tag (the things starting with `--- !u!` are tags).
* Copy yours or the incoming one. Essentially copying the `.yaml` representation of a component.
* Accept changes (depending on which you copied; HEAD if you copied the incoming, or incoming if you copied the HEAD changes).
* Paste the component you copied and ensure _both_ are fully added into the `.yaml` file.
* Ensure that references two both components exist where they need to; this happens if a previous/earlier component has a reference to another.
* Test in the Unity editor that everything works. Note that sometimes there could be a duplicate id error, Unity tries to fix this problem and it _usually_ works. 
This will be hard the first couple times, but will be easy/non-existent if we don't arbitrarily edit prefabs or reorder their components.

However the `.unity` scene files are a whole other story. I have never been able to fully, successfully fix merge conflicts in these because they typically have multiple items spawning in or when we drag in testing components or our new features. Because of this we need to have strict rules on who is approved to work in scenes and a couple rules when working with them.
* First of all, you CAN test your components in a scene _before_ committing your work; you can add in your work, test it out but unless you are designated to edit a specific scene (and they are the _only_ person who can edit that scene). **You must take your work that you've added to a scene and make it a prefab and then `git restore <scene-name>` to revert it back to the most recent commit with no changes from you**. If you do not do this, you commit your changes, the pull request _will_ find it and I will not allow it into the `develop`/`master` branches. This problem becomes harder if you committed your changed in a big batch as ` git cherry-pick` or `git revert` won't be able to solve the problem. Likely it will become harder for you to fix and will be a HUGE PAIN for you; this has happened in 306 and the individual had to reimplement his work. This is how important it is you pay attention to what you are committing. 
  * Similarly do not edit the order of comps in scenes unless you are the only person who is editing the scene. 
* There is a local `.exclude` file you can setup to ignore custom scenes for testing purposes; this is what I did in our 306 project:

<a href="https://ibb.co/cFBtr1t"><img src="https://i.ibb.co/wWkCzRC/image.png" alt="image" border="0"></a>

Inside the file you can add in paths you want to locally ignore. There is also this little header to help deal with getting files out of the git tracking that looks like this: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/9WjLfDF/image.png" alt="image" border="0"></a>

This lets you add in specific scenes or files you do not want to commit (or be added to the `.gitignore` as that makes it really messy and should only ignore files that _all_ developers need to ignore, not local environment/testing files).

With both of these, you will need to specify how prefabs need to work with the scenes/how they need to be added; though that usually will happen in the pull request.

## Committing your work
Once you start working, I recommend trying to do things in workable committable chunks. For example if I was working on player movement and I had the inputs correctly moving the player (but nothing else, no animations, etc.) I would commit that section of working code so anything I do I know I have a working commit I can revert to. This process for committing should become ingrained, it helps a lot. la -a

  1. Do a `git status` to check all the files you have changed are indeed ones you want to change; something I do is leave output/print/error catching statements in various code files, so you will want to ensure they are removed.  
  2. Do a `git diff` or if you have added a bunch of art/textures/sounds instead you can do a `git diff -file-name-here` so that you don't have to look at newly added art/textures/sounds/library packs random assortment of file data and look at one file at a time, this step is important for prefabs, and .cs files, and check that the changes you've made are expected and look correct.
  3. Do a `git add .` if you to add _all_ the files for commit, note you can do `git add fileandpath-name-here` to add in ones you know you want in this commit or if you want to do a `git diff` with all the files you changed that need a look over. 
    3a. If there is a file you do not want to add to the commit, you can do a `git restore fileandpath-name-to-be-restored` and it will remove your changes from that file. This sometimes happen with IDE's adding in random nonsense or new files that do not need to be there (and probably should be in the `.gitignore` file.
    3b. It is important to note that, you do not want to leave files that have been changes in the staging area (these appear red when doing a git status), either it should be committed or restored. Especially if you are going to be moving onto a new branch for a new feature/bug/etc. 
  4. Once you have files added/restored and ready for commit, do either `git commit` which will bring up vi or nano (depends on environment and settings) to type in a commit but I GREATLY prefer `git commit -m "helpful message like, I worked on adding in the enemy turnip animations, this has not been hooked up to the animator controller so some variables may need to be tweaked in the blend tree as needed"`.
  5. Before pushing your changes do a `git pull origin develop` to merge any new changes from the develop branch (which could have been updated with new changes) and ensure your changes still function correctly and no conflicts happen. However if conflicts to happen well this next section should help: 

### Handling conflicts when they happen, despite our best efforts
First things first, when your `git pull origin develop` has conflicts it will say which files are in conflict. While IDE's are based on personal preference but I like VScode because of the multitude of extensions and the interface for dealing with git commit conflicts, this is how a conflict looks in vscode:
 
<a href="https://ibb.co/0Z66Nyz"><img src="https://i.ibb.co/jGQQKkj/conflicts-in-vscode.png" alt="conflicts-in-vscode" border="0"></a>

  Note that these changes can be also viewed side-by-side to get a better picture of what has changed _where_. 

  There are options to above each conflict, `HEAD` is whatever has been changed on your branch and the bottom change usually labelled incoming change is from wherever you are merging the changes from (note this normally happens updating your in progress/WIP branch with changes from others merged onto the `develop` branch). When looking at a `.cs` files typically if multiple people are adding to it you will likely keep both changes, and ensure it still functions, syntax still looks correct, etc., some other files it is trickier, like prefabs.

There is a file under the folder `.vscode` that hides most file types when working with unity: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/N3f8kdc/image.png" alt="image" border="0"></a>

The `settings.json` file has boolean values that tell it to hide certain file types so when navigating through the files and folders in vscode we aren't swamped with `.unity` `.meta` and `.prefab` files; however in the case of dealing with a conflict, we need to see those files (and honestly I never want to try to handle a merge conflict in nano or vi). To change what vscode hides you can edit the file, I prefer `nano`; to do this do a `nano settings.json` or use whatever text editor of your choice.

<a href="https://ibb.co/Jxb83cc"><img src="https://i.ibb.co/B47vnff/image.png" alt="image" border="0"></a>

Everything here is hidden, we can `.prefab` to `true` and it will allow it to be visible in vscode. Note that as far as I can tell `.prefab` files are similar to YAML files, I don't have a good example of a conflict in a prefab but when it happens we can update it here. 

* Once the conflict appears resolved, we need to do a `git status` we usually have to add in the files we want to change. Add in all the files that were in conflict.
  * NOTE at this point you should `git restore .vscode/settings.json` if you edited it to see one of Unity's file types; this reverts only that file back to its original state on the branch (the previous commit essentially). 
* Once the files have been added we need to commit the changes. You can do either `git commit` and during merge conflicts (or successful merges) like this, vi (by default for my terminal) will automatically set the commit message to be something along the lines of merged branch name <branch-name-here>, and add in a comment about fixed conflicts, etc. (note `:wq` in vi will save the commit message and close itself) or you can do a specific message like `git commit -m "merged develop and fixed conflicts  in -named files here-". You don't have to be extremely descriptive when documenting fixing merge conflicts. Now back on track!

### Pushing changes and Pull Requests

Once you have everything committed, merged in develop and fixed in any conflicts, it is time to push. 
* Pushing is easy if you created the branch in github first, and `fetch`ed the branch. A simple `git push` (or the more verbose `git push origin branch-name`) will push up the changes to the correct branch in github.
  * If you created a branch locally, likely it has no remote tracking and want to push it to a branch in the repo, you can do a `git branch --set-upstream local_branch_name origin/whichever-branch-you-want-to-connect`, this sets up your local branch to push/pull from that specific branch in the repo, it feels a tad clunky but has its uses. After the upstream is set you can do a `git push`.
  * Or you can `git push --set-upstream origin the-same-branch-name-locally` note it is important to have the branch name match what you have locally, if not whacky things can happen (though nothing terrible).
The next step is to create a Pull Request to get your branch reviewed!

## Pull requests!~
Pull requests are excellent as it allows others on the team to review each other work but also get familiarized with the process that happens a lot in work environments. Pull requests serve a couple purposes:
1. Review code and ensure it is up to standard.
2. Review that all the changes in a ticket (feature usually) met all the requirements or that a change actually fixes the bug _without_ introducing more.
3. An automated workflow runs a build process to ensure no complier error happens during the build phase.

Typically when a branch has a change there will be a notification to create a new pull request or you can go to the Code tab and click branches, then find your branch and click the `create pull request` button:

<a href="https://ibb.co/0KX5s72"><img src="https://i.ibb.co/gd7Y429/image.png" alt="image" border="0"></a>

!! need a good example of a PR when we have a non trivial one!! Once I have a decent example I will add them here.

To write a good pull request, add in how the reviewer needs to setup the changes and how to test the changes; for example, if someone worked on AI, the pull request should say something like: "All enemies have been updated to have the AI attached automatically, to test the reviewer will need to drag an enemy prefab into a scene, drag in the `wallCollisionAvoidanceSystem` and hook it up to the enemies `risk` variable until their AI script. They should follow the player as they move and avoid walls/move around walls". 

A pull request should also describe what has changed and what has been added, this can be fairly vague, you don't need to describe line by line the code changes in each file but a general explanation "Added in the images for character animation, adjusted their scale, and created the animations, animator and used a blend tree to animation the player during movement". 

Also if you need something to be put into a scene but couldn't because you were not designated to make scene changes, explain that process as well in the pull request.

### When you need to fix things in your PR
Sometimes there will be something that needs to be fixed/adjusted. Likely this could be a bug that was introduced, or something doesn't quite work as intended, there is a break in the style guide, etc. Usually issues arise because your branch is stale/behind develop so you need to ensure you are merging in develop and keeping your branch update. 

### How to be a reviewer on a PR
Anyone can review and PR and it is good experience to get used to looking at other peoples code. These are the relative steps to review a PR:
* The PR itself checks that the branch related to the PR is up to date with `develop` this means that if there are a lot of PRs their branches will need to be updated with `develop` before it is allowed to be merged in (this is to ensure no merge conflicts happen!) and has a build step to try and build that branch into an executable game, if it fails it will not let the PR be merged into the `develop` branch. 
* You will first need to read the PR and understand what this feature sets out to do, or bug fixes fix. 
* You will then need to ensure the coding sections is up to standard (Following the coding standards which still needs to be decided on).
* Ensure no un-authorized changes to scenes.
* Checkout the branch locally and test the changes with the system.
* Request changes or approve the PR!
If all checks have passed and the PR has one approving reviewer, it can be merged into `develop`. 

