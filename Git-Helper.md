# Git Cheatsheet
This page lists the most common actions you will be performing in git. It assumes that you will be using the git command line interface (since that is what I know how to use), although you can also use a graphical tool such as JGit for Eclipse. If you do use a tool such as JGit, the development steps and process will be the same except you will use the tool to issue the git commands. If something does not make sense or does not work let me know and I (Ana) can help, or if you figure it out on your own feel free to make updates or corrections to this document.

In addition to this cheat sheet, the tutorial Nigel sent out is great and should help you get up to speed. Here is the link:

[https://www.codeschool.com/courses/try-git](https://www.codeschool.com/courses/try-git)

## Initial git set up

### Install git and set up your identity

First, you should follow the instructions in the following two pages:

[http://git-scm.com/book/en/Getting-Started-Installing-Git](http://git-scm.com/book/en/Getting-Started-Installing-Git)

[http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup)

for installing and setting up git.

### Set up git push to default to pushing the current branch

From your command line run:

`git config --global push.default current`

### Set up the text editor you want to use with git

The default text editor that git will use (generally Vi) might not be the text editor you want to use (I use sublime text). You can change the text editor git will use by running

`git config --global core.editor <text-editor-cl>`

from the command line. First you may need to set up your terminal to open your text editor of choice using <text-editor-cl>. If you need help with this let me know.

### Clone the class project repository

In your terminal, go to the folder where you want the class project to be located on you computer and type:

`git clone https://github.com/witboston/CS673.git`

Git should ask for your username and password and then create a folder named CS673 with the current master branch

## Git Branches

You should write new code in git branches.

### To see which branches you have in your local git repository and which branch you are currently on

Run

`git branch`

from the command line in your git repository folder. The branch you are currently on will have an astrix next to it.

To switch to a branch

Run

git checkout <branch-name>

To create a new branch

git checkout -b <your-new-branch-name>

The new branch will branch off whatever branch you were previously on and contain all the commits from that branch (on your local machine).

To pull down a team member's branch, which has already been pushed to Github

git fetch origin <remote-branch-name>

git checkout <remote-branch-name>

To update a branch that already exists locally with new commits from Github

Checkout the branch and run

git pull

Committing your work

Once you have written some code on your branch and would like to save your work, this is how you do so:

Review the changes you made

You can see a list of files you added, deleted or modified since your last commit by running

git status

To see the specific additions or deletion you made to a file run

git diff <file-name>

Add files to the staging area

You can add files to the list of files to be committed by running

git add <file-name>

Alternatively you can add all new or modified files by running

git add .

Wildcard works too such as

git add <sub_folder_name/*>

If your changes include deleting a file, you should use git add -u instead of just git add to include those changes.

If you accidentally add a file you don't want to commit you can remove it from the staging area by running

git reset HEAD file-name

Commit the changes on your branch

Once running git status shows all the files you would like to commit as staged to be committed, run

git commit -m "A description of your commit"

to commit the files.

Review the commit history of your branch

git log

Shows the commit history of your branch

Share your branch on Github

git push

Pushes your branch (or the commits since the last push) to Github

Merging

Here is how you go about merging code from other branches (or updates to master) into your branch

Pull down any remote changes to the branch you want to merge in from Github

git checkout <other-branch-name>

git pull <other-branch-name>

Merge the other branch into your branch

git checkout <your-branch-name>

git merge origin <other-branch-name>

If there is no conflict between your branch and the other branch you are done! However if both branches modified the same lines in the same file since the last commit they have in common, git will inform you that you will have to resolve merge conflicts. Git will display a list of files with merge conflicts and mark the location of the conflict and include both versions in the file. You will need to open each file with merge conflicts and update it to the version of the code that you would like to keep. While you are in the process of merging

git status

will give you a list of the files that still have unresolved conflicts. Once you resolved all the conflicts, commit the merged code by running

git commit -m <a-commit-message>

Submitting your code to code review

Once you are done with the work you intend to do on your branch, you should submit it to code review. Depending on various factors such as how large and independent your update is, your branch will be merged either into master or into a shared staging branch when it passes code review. Check with Nigel about which branch you will be opening a pull request against if you are not sure. To submit your code to code review you should:

Merge the branch you are submitting your branch to into your branch
Push your branch to Github
Click open "Pull Request" from the branch view on Github
Specify which branch you would like to open a pull request against (master is default) and click "Open Pull Request"
This creates a pull request and sends an email out to everyone on the team. Once a pull request is open, other members on the team can comment on individual lines of code which differ in your branch relative to the branch you are merging to.

Other Useful Commands

Checking out a different version of a file

git checkout <file-name>

Can be used to load a committed version of a file. If you do not specify which commit you would like to load the file from, git checkout loads the file from the latest commit on your branch. Alternatively,

git checkout <commit-id> <file-name>

loads the version of the file from the specified commit, and

git checkout <other-branch-name> <file-name>

loads the version of the file from the tip of another branch. Be careful with git checkout because it clears uncommitted changes to your file and there is no way to restore those changes.

Temporarily stashing your work

git stash

temporarily stores your uncommitted changes in the stash. An example of when this is useful if you want to work on a different branch before you are ready to commit your work. To retrieve your changes you can either run

git stash pop

which deletes your stash after loading your stashed changes or

git stash apply

which doesn't. New stashes are layered on top of old stashes in the stash history. You can see a list of your stashes using

git stash list

and apply an older stash using stash@{<stash_depth>}. For example:

git stash apply stash@{2}

The stash exists outside of branches so you can stash changes in one branch and then apply them to a different branch.