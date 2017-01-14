# Initial setup
## Forking
To get started, you'll first need to make a fork of the auvic-uvic RedHerring repository.
Go to the [RedHerring repository](https://github.com/uvic-auvic/RedHerring)and hit the fork button in the top right. You should now have a 'copy' of the entire repo in your own profile. This is where you will do all of your work.

Each Git repo has branches, which are like a different version of code. Think of them like a completely different copy of the code. Each repo has a **master** branch, which is where all the working code should be stored. In the proper git-model, you shouldn't work directly on the master branch, instead you should create a different branch for each issue/section of the code you are working on. 

On your own github fork, there is a button with a little arrow on it under the commits tab which says **branch: master** (middle of the page on the left). Click the button, and there will be a field which says **Find or Create a new branch**. Write any name you want, for example _dev_ and hit enter.

## Cloning
You have a copy of the codebase in your github, but you now need to get that onto your computer where you can actually work on it. Once you have setup your linux (either Ubuntu or Mint) machine, open a terminal session, navigate to your documents

`cd ~/Documents`

and run the following git command to download/clone the repo to your machine.

`git clone https://github.com/<YOURUSERNAME>/RedHerring.git`

This is an exact copy (or clone) of what is one your github, including the branches. Because we don't want to work on master we're going to change the current working branch from master to dev (or whatever name you have it).

`git checkout dev`

You are now free to start working on the code.

## Syncing
You are probably not the only one working from the original repo (in our case uvic-auvic/RedHerring). So in the time between now and when you initially forked the repo, many changes could have been made to the initial repo. These changes may or may not relate or effect what you are working on, but it is still important to have your code updated with the latest changes to avoid having any conflicts arise when it is time to submit your work. In order to sync your fork, you will need to add the original repo as the upstream branch.

`git remote add upstream https://github.com/uvic-auvic/RedHerring.git`

# After you have finished your work
## Syncing
The previous command added an upstream repo to your remote's list, but hasn't updated. The following 3 commands will update it. This should be run after you have completed all your work, and also periodically to ensure you have the latest code (in the master branch).

`git fetch upstream`

`git checkout master`

`git merge upstream/master`

When you run the above 3 commands, the upstream changes are only implemented in your master branch, not your dev branch. Whenever you want to update your dev branch you should first commit all the work you have already done

`git checkout dev`

`git add file.c # or whatever files you have been working on`

`git commit -m "Added file.c which does something" # short but succinct commit message detailing your changes` 

Now the part that might cause problems, merging the repo changes with yours. If there are any conflicts an editor will open and ask you which of the 2 versions you want to keep. You should generally go with the _master_ version of code, unless it is something you are working on.

`git checkout dev`

`git rebase master`