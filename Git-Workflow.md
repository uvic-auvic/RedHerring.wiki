# Initial setup
## Forking
To get started, you'll first need to make a fork of the auvic-uvic RedHerring repository.
Go to the [RedHerring repository](https://github.com/uvic-auvic/RedHerring) and hit the fork button in the top right. You should now have a 'copy' of the entire repo in your own profile. This is where you will do all of your work.

Each Git repo has branches, where each branch is a completely separate copy of the code. Each repo has a **master** branch, which is where all the working code should be stored. In the proper git-model, you shouldn't work directly on the master branch, instead you should create a different branch for each issue/section of the code you are working on. 

On your own github fork, there is a button with a little arrow on it under the commits tab which says **branch: master** (middle of the page on the left). Click the button, and there will be a field which says **Find or Create a new branch**. Write any name you want, for example _dev_ and hit enter.

## Cloning
You have a copy of the codebase in your github, but you now need to get that onto your computer where you can actually work on it. Once you have setup your linux (either Ubuntu or Mint) machine, open a terminal session, navigate to your documents

`cd ~/Documents`

and run the following git command to download/clone the repo to your machine.

`git clone https://github.com/<YOURUSERNAME>/RedHerring.git`

NB: This will not clone the Gazebo_model (but will made the directory for you). To clone Gazebo_models, either 
run the commands in the misc section or use the following in place of the above command.

`git clone --recursive https://github.com/<YOURUSERNAME>/RedHerring.git`


This is an exact copy (or clone) of what is one your github, including the branches. Because we don't want to work on master we're going to change the current working branch from master to dev (or whatever name you have it).

`git checkout dev`

You are now free to start working on the code.

## Syncing
You are probably not the only one working from the original repo (in our case uvic-auvic/RedHerring). So in the time between now and when you initially forked the repo, many changes could have been made to the initial repo. These changes may or may not relate or effect what you are working on, but it is still important to have your code updated with the latest changes to avoid having any conflicts arise when it is time to submit your work. In order to sync your fork, you will need to add the original repo as an upstream branch.

`git remote add upstream https://github.com/uvic-auvic/RedHerring.git`

# After you have finished your work
## Syncing
The previous command added an upstream repo to your remote's list, but hasn't actually synced anything yet. The following commands will achieve that. This should be run after you have completed all your work, and also periodically to ensure you have the latest code (in the master branch).

`git fetch upstream`

`git rebase upstream/master master`

## Merging
When you run the above 2 commands, the upstream changes are only implemented in your master branch, not your dev branch. Whenever you want to update your dev branch you should first commit all the work you have already done

`git checkout dev`

`git add file.c # or whatever files you have been working on`

`git commit -m "Added file.c which does something" # short but succinct commit message` 

Now the part that might cause problems, merging the repo changes with yours. If there are any conflicts an editor will open and ask you which of the 2 versions you want to keep. You should generally accept with the _master_ version of code, unless it is something you are working on.

`git checkout dev`

`git rebase master`

What is happening is that we are rebasing the dev branch with master. This means we are modifying it's history, to make it look like we had been working on master all along.

## Pushing
After all the conflicts have been resolved, and you have tested your code, merge with master and push the master branch back to your GitHub, along with the others if you want (I usually just delete them afterwards)

`git checkout master`

`git merge dev`

`git push origin`

## Pull Requests
Pull requests are a git feature where external branches, which originate from the same codebase, can be merged back into the original codebase. This allows for mass code collaboration from third-parties. GitHub has a useful feature which will allow us to review the changes in a pull request and allow the admin to give feedback on the completed work in an iterative process to ensure the new additions will not break anything. 


To start a pull request go to the RedHerring repo on your GitHub profile and there should be a green-button which says pull request, next to a note about the changes made on your branch. Hit the button, fill out the form detailing what you did. Make sure in the title you write _Fixes #X_, where X is the issue number from our issues list. Submit the request and wait for a response.


If it is accepted, you wont have to do anything else except delete the branch it's attached to. If it is not accepted then you will have to make a few more changes to that branch. The Pull Request will automatically be updated with your latest commit/push once you complete it.


## Post Pull Request
After your pull request has been accepted, and merging has gone through it is time to update your fork with the main repository (fast-forwarding).

`git fetch upstream`

`git checkout master`

`git rebase upstream/master master`

If you want to update any of your branches you should rebase them off of master (because they are based off of master)

`git checkout dev # or replace dev with any branch-name`

`git rebase master`

All your branches should be up to date, now update your Github repository.

`git push origin` 

or if you only want to push certain branches

`git push origin master`

`git push origin dev`

# Misc
## Useful Git commands
In case git keeps pestering you about your CMakeLists.txt file run this

`git update-index --assume-unchanged CMakeLists.txt`

to undo

`git update-index --no-assume-unchanged CMakeLists.txt`

## Update Gazebo_Models
We have our Gazebo models, in another repo, which is also listed as a submodule in RedHerring. When you clone RedHerring, you won't by default clone Gazebo_Models.

To clone:

`cd RedHerring/ros/src`

`git submodule update --init Gazebo_models`

To update:

`cd RedHerring/ros/src/Gazebo_models`

`git checkout master && git pull`

`cd .. && git commit -m "Updated submodule to latest commit"`