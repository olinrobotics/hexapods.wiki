A brief note on how to work with github. Assume your branch name is "mybranch". 

Another helpful tutorial exists https://github.com/olinrobotics/olinrobotics.github.io/wiki/Tutorial:-Basics-of-Github. 

## First, some basics. 

#### Local vs Origin

Basically, files stored on your computer are "local". Files on the cloud are in "origin". When you make edits on your computer and save them, they get saved to your local repository. To move edits between "local" and origin, you use the commands "push" and "pull". If you make an edit, you should always push it to origin. That way, if anything happens to your computer, you can still access your code. 

#### Branches

Everyone in hexapods should have their own branch. You download and work on your own version of the files. That way, if you accidentally break everything (which I have done!!), it won't affect anyone else's work. The "master" branch is the official code that works and will be run. IMPORTANT: Anything you push to master should be working code! Else, leave it on your branch. 

#### Setting up

When you start on the team, you should create your own branch. To get it cloned to your "local" files, click "clone or download" on the homepage of the code in github to get the address. Then, in your terminal, where you want the files to go, run:

       git clone http://github.com/olinrobotics/hexapods

This will create a local repository to store your files. 

#### Common commands

       git pull

This will look at "origin" for whatever branch you're working in, and update "local" to match. 

Pushing code from "local" to "origin" is a little trickier. If it's a new file, you need to first run:

       git add filename.ino

This will tell git that it needs to upload this file. After that, regardless of whether the file is new, you need to commit your changes. You should include a commit message to let everyone know what has changed in the new code. This is super helpful if you need to do version control. "Push" will push your local edits to origin, so your code now exists in the cloud. 

       git commit -m "Now with better comments!"
       git push

We also have to deal with a second dimension of git, which is branches. "Checkout" will change which local branch you're working in. 

       git checkout mybranch

You'll want to "merge" changes both from master to your own branch, and from your branch to master. The branch that you are currently in is the "target" for the merge. For example, if you want to update your code from master, you need to be in mybranch. Then:

       git merge master


## General Procedure for Merging Updated Code to Master

Note that most of this is useful to run before you start working on something, to double-check that you are editing the most recent code. 

Move computer to the master branch and pull origin-master to local-master. This will make sure your "local" master code is updated. Trust me, the following will help minimize merge conflicts. 

       git checkout master 
       git pull 

Move computer to your branch (here, called "mybranch"). Merge updates from local-master to local-yourbranch.
       
       git checkout mybranch 
       git merge master 

Fix any merge conflicts, then go back to master, and merge your changes into the master branch.
 
       git checkout master
       git merge mybranch

Once you've done that, you should push the new, updated local-master code to origin-master, such that other people can get to it. 

	git push origin master


