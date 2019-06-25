# Git :octocat:
June 24, 2019


I've come to quickly realize that git is huge for software development. Whether you use the hosting facilities of github, bitbucket or gitlab, what is important is understanding what it does and why it is so important to use it properly and effectively. I've only used github so forgive any discrepancies you may find if you use others.

**What is git?** Well, in a few words, it's free, its open source, and all it's a distributed version control system. But what does that mean?! Well, its a system, i.e. a way to control, organize and maintain the integrity of the project when collaborating with other developers. It was also created by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) the main creator of [Linux](https://en.wikipedia.org/wiki/Linux) and it is now maintained by [Junio C Hamano](https://en.wikipedia.org/wiki/Junio_Hamano) who now works for [Google](https://en.wikipedia.org/wiki/Google).

**What does it look like in practice?** The distributed part refers to the fact that it's not stored in a single location, every collaborator has a copy of the complete project source code and they can then create new **branches** to work on specific parts of the code, or specific functionality that then can be **merged** back into the original code. Thus, as the project develops, it will have a history of all the changes made to the files, with who has worked on what, and most importantly, all the while making sure there are no issues when all the merges happen.

**Why is git important?** As I mentioned above, maintaining the integrity of the source code of a project is important. It also allows you to work on it offline, not needed to be constantly updating changes made as you're working on a part of the code. Another important aspect is that you can divide the work into branches that then can be divided to tackle issues or create new parts of the project, without the need to be on top of other developers to see what they're doing. All these things make the project move along faster, and with fewer issues. It is important to note that when someone wants to merge a branch into the main branch, a.k.a the **master** branch, someone else should review and approve the merge to avoid conflict and making sure that the changes are indeed what was intended.

### - Git commands to remember -
As I learn more commands worth remembering, I'll update the list below... Note that the < > are not to be included in the code.

The basic flow of working on a branch is to add changes, commit them, push them to origin <branch> and, then, if you're ready to merge, have a collaborator merge them to the origin master branch. 

`git config --global user.name "<user_name>"`  
Sets the user name for your commits

`git config --global user.email "<user_email>"`  
Like the previous one, it sets the email

`git status`  
Shows your files committed or yet to be committed

`git init <repository_name or file path> `  
This will start a new repo a.k.a repository

`git log`  
Lists the version of the branch you're working on

`git branch`  
Lists the branches while the green one signals current branch

`git checkout <branch_name>`  
Lets you change working branch to a different one

`git checkout -b <branch_name>`  
Creates a new branch for you to start working on and switches you to it

`git pull origin master`  
It pulls down the most up-to-date version of the master branch

`git add <file_name>`  
Stages files to be committed, i.e. files that have changed since the last time you pushed changes to your branch

`git add -A` & `git add .`  
First one adds **all** files to the staging area. The second one adds files in the **current directory**.

`git commit -m "<message_here>"`  
Commits changes added previously with a descriptive message of changes made for future reference

`git push <remote> <branch>`  
This pushes -opposite of fetch- all staged changes to the branch specified which is often in the remote "origin"

`git clone <url>`  
This copies and makes a repository of the cloned repo in your account

`git rm <file>`  
Stages the deletion of that file

`git merge <branch_name>`  
It allows you to merge the contents of the specified branch into current one

`git stash save`  
Stash is a way to "Save" your staged changes locally so you can later access them

`git stash list`
This command lists all those saved stashes

`git stash pop`  
This command pulls out the last stashed save

`git stash drop`  
This command gets rid of the last stashed save