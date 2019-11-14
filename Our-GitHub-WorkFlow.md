# Welcome to the CS465-565-final-project GitHub Workflow wiki!

## Stage One - Update Your Sandbox to Newest Release


If you have not initialized the git repo:
* `My_Sandbox$ git clone https://github.com/xc5kxc/CS465-565-final-project.git`

If you have already cloned, and/or just need to update to newest change:
* `My_Sandbox\CS465-565-final-project$ git pull`


## Stage Two - Make Changes and Merging Them

Before making changes, you will need to create a branch, because **pushing to head-release directly will fail** as a result of our rule to enforce code-review and branching/merging. 

About branches: [3.1 Git Branching - Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)




***
Two Step:
* Create Branch: `$ git branch <branch_name>` 
* Switch to new Branch `$ git checkout <branch_name>` 


Or, Shortcut:
*  `$ git checkout -b <branch_name>`
***
Now make the changes you plan to make, staging and committing as usual.
***
**Push your new branch:**
* `git push -u origin <branch_name>`
***
**NOTE:** You can also create branches via the GitHub interface, and then switch to that branch once you update your working directory.
***

Now you are tracking your changes on the remote repository, and the branch is available on GitHub to initiate a pull request. You may continue development on this branch as you normally would until the changes you are making are done. When you are ready for your code to merge into `head-release` just initiate a pull request on GitHub.  

***
# Example
Here is an arbitrary example from our codebase. 
* Step One: update my repo - `My_Sandbox\CS465-565-final-project$ git pull`
* Step Two: make changes. - I added a file called testing_branch.txt to a new branch. 
1. New branch: `$ git checkout -b testing`
2. Add File, stage and commit
3. Update the remote repo with my new branch: `git push -u origin testing`

Now there is a new branch on GitHub which prompts us to view it and/or initiate a pull request. You can see in the image below that now there are 2 branches instead of 1 and that there is a prompt to initiate a pull request whenever we are ready. 

![](https://raw.githubusercontent.com/xc5kxc/CS465-565-final-project/head-release/images_for_wiki/GitHub%20Example%201.jpg)

***
Also of note is the fact that my new file _testing_branch.txt_ is nowhere to be seen on the master branch. In the next figure we can see that if we navigate to the new branch, my file is indeed being tracked. 
![](https://raw.githubusercontent.com/xc5kxc/CS465-565-final-project/head-release/images_for_wiki/GitHub%20Example%202.jpg)


***
Merging
![](https://raw.githubusercontent.com/xc5kxc/CS465-565-final-project/head-release/images_for_wiki/GitHub%20Example%203.jpg)
Here we see that we we enter a pull request, we can assign reviewers to it to get approval to merge with head-release. 

***
Now, after getting the pull request approved, the changes from the testing branch show up in the master branch:
![](https://raw.githubusercontent.com/xc5kxc/CS465-565-final-project/head-release/images_for_wiki/GitHub%20Example%204.jpg)




