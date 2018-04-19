# A Guide for Junior Developers

If you're learning how to code or need a hand learning new dev skills, here's some great info to help you get started contributing! For setting up the app on your local machine, see the README on the front of the repo!

Keep your terminal open. We will add some files to the new 'projects' directory you just created. All 

## Installing Git

If you're using a Mac or Linux machine, git should already be installed. Otherwise:

Linux
```
sudo apt-get install git git-flow
```
Mac
```
brew install git
```
Windows
1. Download [installer](https://git-scm.com/downloads). 
2. Open *git bash* 
3. Use git bash in place of the command terminal

*Note:* Windows 10 should have git functionality built into the command terminal

## Using Git in Command Line

If you're new to the command line, please complete this [hands-on tutorial](https://try.github.io) to get familiar with Git.
Git has a lot of functions to Explore.

#### Setting up a local version of a repository
1. On the [Github webpage](https://github.com/openoakland/TrashTalk/), Fork OpenOakland/TrashTalk into your personal repository
2. In the terminal, Clone the repository.
```
git clone https://github.com/YOUR_ACCOUNT_NAME/TrashTalk.git
```
3. Open project file directory
```
cd TrashTalk
```
4. Check name of repository
```
git remote -v
```
Should return:
```
origin  https://github.com/openoakland/TrashTalk.git (fetch)
origin  https://github.com/openoakland/TrashTalk.git (push)
```
5. Change name of master repository

Master Repositories should be called *upstream*. Personal Repositories should be called *origin*.
```
git remote rename origin upstream
```
Checking name change
```
git remote -v
```
```
upstream  https://github.com/openoakland/TrashTalk.git (fetch)
upstream  https://github.com/openoakland/TrashTalk.git (push)
```
6. Add personal repository 
```
git remote add origin https://github.com/YOUR_ACCOUNT/TrashTalk.git 
```
7. Check that both repositories are present and named appropriately
```
origin  https://github.com/YOUR_ACCOUNT/TrashTalk.git (fetch)
origin  https://github.com/YOUR_ACCOUNT/TrashTalk.git (push)
upstream        https://github.com/openoakland/TrashTalk.git (fetch)
upstream        https://github.com/openoakland/TrashTalk.git (push)
```

#### Coding
You can now open up your favorite [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) and code a work of art. Some good ones are [PyCharm](https://www.jetbrains.com/pycharm/) and [Visual Studio Code](https://code.visualstudio.com/). Once you're ready to share your progress, follow these steps.

#### Sharing Code
1. Checkout a new branch, using whatever name makes sense to you
```
git checkout -b yourbranchname
```
2. Add your changes to your new branch, with its sweet custom name
```
git add .
```
3. Commit those clever changes you just added to your branch. Include a message that explains why your code is so awesome.
```
git commit -m "Put a message here about the changes."
```
4. Push the commit and let the world bask in your brilliance. Make sure its to your repository by specifying *origin*
```
git push origin yourbranchname
```
5. On the Github webpage, go to your forked repository. In the branch drop down menu on the left, select the branch you just added. Click the "New Pull Request" button. Fill out the form and submit it. Now your code changes are posted for others to review and merge.

#### Staying up to date
If another contributer updates the master repository, make sure you have this update before making your own changes.
```
git pull upstream
```
