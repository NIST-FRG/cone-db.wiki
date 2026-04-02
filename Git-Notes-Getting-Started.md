### Overview

1. Fork the NIST-FRG/cone-db repo
2. Checkout the main branch
3. Setup the remote upstream repo
4. Make changes in your local repo
5. Stage your changes (git add)
6. Commit your changes
7. Push your changes to your GitHub repo (origin)
8. Submit a pull request to NIST-FRG/cone-db
9. Accept or cancel the pull request (if you are a project member).


### Introduction

There are several ways to contribute to a project with Git.  Since most of the current collaborators on this project are "newbies" to Git, the purpose of this Wiki is to prevent "wild west" code slinging by setting some guidelines for workflow.  These are guidelines, not laws. This guideance is based on the [workflow](https://github.com/firemodels/fds/wiki) used by the Fire Dynamics Simulator (FDS) development team. Following this workflow adds a level of quality assurance to the project. Notes describing how to perform specific tasks using Git are given [here](https://github.com/firemodels/fds/wiki/Git-Notes:-Miscellaneous-Features).

The Git guru is Scott Chacon.  Here is a link to his [Pro Git book](https://git-scm.com/book/en/v2). Chapter 2 on Git basics and chapter 3 on branching are especially useful.  And here is a link to his long [YouTube video Introduction to Git](https://www.youtube.com/watch?v=ZDR433b0HJY).  There is a ton of information here.

Another resource is [this Git course](http://gcapes.github.io/git-course/) by [Software Carpentry](https://software-carpentry.org/).

The step-by-step instructions below are meant to distill most of this down to a workflow we can all follow.  Let us know if something does not work right.

### Getting Started

#### Install Git on your local machine
Mac and Linux users will likely already have Git installed.  To confirm this, open a terminal and type
```
$ git --version
git version 2.51.2
```
To install Git for Windows go [here](https://git-scm.com/download/win). 

#### Create a GitHub account
If you do not already have one, create a [GitHub](https://github.com/) account.

#### Do some local configuration
You will need to set your Git configuration so that the remote server knows who you are when you are pushing.
```
$ git config --global user.name "John Doe"            # need not be GitHub username
$ git config --global user.email john.doe@example.com # same as GitHub account
$ git config --global color.ui true
```

Windows users *may* need to add the following to their configuration file.  In theory, the `.gitattributes` file should take care of this.  However, if you are a Windows user and upon cloning the repo and doing a `git status` you immediately see modified files this is most likely due to problems with [line endings](https://docs.github.com/en/github/using-git/configuring-git-to-handle-line-endings). To solve this problem, first delete the repository (see [removing repositories](https://github.com/firemodels/fds/wiki/Git-Notes-Removing-Repositories)), then add the following to your [git configuration](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration),
```
$ git config --global core.autocrlf true
```
and finally clone your fork again (see "Clone the forked repos" below).  Cd to the repo directory and do another `git status`; hopefully there are no modified files.


#### Fork repos from NIST-FRG
Go to the [NIST FRG](https://github.com/NIST-FRG) organization GitHub page.  For each project you want to work with, fork the corresponding repo(s) over to *your* GitHub account by clicking the fork icon on the upper right. If you cannot find this repository, please email [Isaac.Leventon@nist.gov](mailto:Isaac.Leventon@nist.gov) and share your Github username to request access. You will now have a copy of the cone-db repo in \<username\>/\<cone-db> on GitHub.  

#### Clone the forked repos
The repo you will work from is now in your space on GitHub. To get this repo to your computer you need to clone it.  There are a few ways to do this.  For example, see the "Clone to Desktop" and "Download Zip" buttons to the right side of your project page or using the Github Desktop Application, as described below. If you are just starting out and do not have Github Desktop, you can clone the repository using an SSH key in bash/terminal. However, you clone the repository, DO NOT PLACE YOUR LOCAL COPY IN YOUR ONE DRIVE, ICLOUD, OR OTHER CLOUD BASED FOLDERS. The automatic updating and saving from these features can disrupt Github Version Control.

**IMPORTANT: Repo names cannot be changed because many relative paths are hardwired into the scripts in the project.** 

##### Cloning with SSH Keys
Within git bash or terminal (Windows or Mac), change directory into the location you would like to clone the repository. Again, make sure this directory is not cloud updated. Folders within your C drive should be fine.

Enter the following command to generate an SSH Key with the same email you used to set up your Github Account.
```
$ ssh-keygen -t ed25519 -C "your_email@example.com"
```
When prompted for a file, hit Enter to save to the default:
```
/c/Users/<username>/<rest_of_path./.ssh/id_ed25519
```
Enter a passphrase [or empty/just hit enter for no passphrase]. Once complete, you should see:

```
Your identification has been saved in /c/Users/itl2/.ssh/id_ed25519

Your public key has been saved in /c/Users/itl2/.ssh/id_ed25519.pub
```
Open the .pub file in a text editor, copy the text, and add this key to GitHub. Go to your profile on github.com after logging in. Click settings, SSH and GPG keys, New SSH key. Paste the contents of your .pub file. Select Authentication Key. Check that this worked by returning to bash; if you type the command below, you should see:
```
$ ssh -T git@github.com
Hi <username>! You've successfully authenticated, but GitHub does not provide shelcess.
```
Once you have confirmed your SSH key is authenticated, go to your fork of the repo on the Github website. Click the green "Code button", then click SSH and copy the provided link "git@github.com:Username/cone-db.git". In the same bash/terminal directory where you generated your SSH key, input the following commands to clone your fork of the repo and link it to the upstream (original) repo.

```
git clone git@github.com:Username/cone-db.git
git remote add upstream git@github.com:NIST-FRG/cone-db.git
```
To check that you have set everything up correctly input the following git command. You should see this output.

```
$ git remote -v
origin  git@github.com:Username/cone-db.git (fetch)
origin  git@github.com:Username/cone-db.git (push)
upstream        git@github.com:NIST-FRG/cone-db.git (fetch)
upstream        git@github.com:NIST-FRG/cone-db.git (push)

```

If additional "upstream" repos exist, then you need to remove them.
```
$ git remote rm <repo-name>
```

##### Cloning from within GitHub Desktop
This method is ideal if you already have the application open. Using the github desktop application to clone our original repo can often help with security/login issues.

1. Open GitHub Desktop and make sure you're logged in.
2. Go to the top menu bar and select File, then click Clone Repository.
3. In the "Clone a Repository" window click the GitHub.com or GitHub Enterprise tab to see a list of your available repositories. Click the desired repository from the list.
4. Make sure your local path looks something like: C:\Users\itl2\Documents\Github\NIST-FRG\cone-db
   * Make sure this path is on a *local hard drive* (emphasis on C:\Users\..), NOT a cloud location (Onedrive, etc.). This is critical for Git tracking of files.
5. Click the Clone button at the bottom of the window to start the process. 
6. Once cloned, you will have a full local copy of the repository. GitHub Desktop can help you sync changes (push and pull) between your local and the remote version but we'd prefer you follow the workflow below (e.g., using the Git Bash Terminal). 

#### Staying up to date with the central repo
Upon first cloning the repository, an exact copy of the fork on your Github webpage is copied to your computer. However, the upstream version will constantly be updated by you and others. To stay up to date, perform the following steps daily. 
1. In bash/terminal, cd into the cone-db directory.
2. Enter the command '$ git remote update' to check the status of the upstream and origin copies of the repository.
3. Enter the command '$ git pull upstream main' to bring in any changes from the upstream repository to your local clone.
4. Enter the command '$ git push origin main' to push those changes to your online fork.

Note that if you have made any changes to version-controlled files that were also changed in a different way by someone else, you may receive a merge conflict. In this case:

1. Identify the conflict: Git will mark conflicted sections in your files with <<<<<<<, =======, and >>>>>>> markers.
2. Resolve manually: Edit the file to keep the changes you want (remove the conflict markers- in most cases, accept the upstream changes).
3. Mark as resolved: Run $ git add <filename> for each resolved file.
4. Complete the merge: Run $ git commit -m "Resolve merge conflict in <filename>" to finalize the merge.
5. Push the resolution: Run $ git push origin main to push the resolved changes to your fork.

If you would like to simply take the upstream version of a file or folder, you can also run 'git checkout upstream/main -- path/to/folderorfile.'

#### Updating the central repo
When you have made changes to a file that you would like to go to the central repository, you must commit them and create a pull request. The following assumes you have already updated your repo via git pull.
1. In bash/terminal, cd into the cone-db directory.
2. Enter the command '$ git status' to see how your local repo compares to the origin. It also shows version-controlled files that have been modified in red, followed by untracked files in red. If you are in a subfolder of the repo, '$ git status *' will limit the output to that subfolder. The command 'git status -uno' will show the status of all files in the repo that are tracked.
3. Stage the files you want to push using the command '$ git add path/to/file'. When you use git status again, these files will appear in green as being staged to commit.
4. Once all of the files you want have been staged, enter the command '$ git commit -m "what you did". This will package all staged changes into an official version controlled state that can go to the other repos.
5. Enter the command "$ git push origin main" to send that commit to your online fork, updating it.
6. Go to your fork page on the github website. You will see a message saying "This branch is 1 commit ahead of NIST-FRG/cone-db:main." Click the word commit, which should be a hyperlink.
7. You will be brought to a page where you can see what changes were made. Review them to ensure they are correct, then click the green "Create Pull Request."
8. Add a description of what changes were made and click "Create pull request" again. This request will be merged into the central repo by an admin.

