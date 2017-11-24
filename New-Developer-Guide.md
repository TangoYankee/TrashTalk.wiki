# A Guide for Junior Developers

If you're learning how to code or need a hand learning new dev skills, here's some great info to help you get started contributing! For setting up the app on your local machine, see the README on the front of the repo!

Keep your terminal open. We will add some files to the new 'projects' directory you just created. All 

## Git

If you're using a Mac or Linux machine, git should already be installed. Otherwise:

```
## Linux
sudo apt-get install git git-flow

# Mac
brew install git
```
Windows users can download this [installer](https://git-scm.com/downloads). When you're done type 'git bash' into the start menu. This will open a terminal that you can use to download the files.

If you're new to the command line, [please complete this hands-on tutorial to get familiar with Git](https://try.github.io).

There's a ton to know about git, but all you need for now are a few key commands. First clone the repository.

```
git clone https://github.com/YOUR_ACCOUNT_NAME/TrashTalk.git
cd TrashTalk
git remote add upstream https://github.com/openoakland/TrashTalk.git
git remote add origin https://github.com/YOUR_ACCOUNT/TrashTalk.git
```
Keep your master branch updated. Before you begin working, always run the following:
```
git pull upstream master
```

To begin making changes to files, first create a new branch (name it what you want):
```
git checkout -b yourbranchname
```

Make your changes. When you're done:
```
git add .
git commit -m "Put a message here about the changes."
git push origin yourbranchname
```

Then go to your forked repository. In the branch drop down menu on the left, select the branch you just added. Click the "New Pull Request" button. Fill out the form and submit it. Now your code changes are posted for others to review and merge.

This will download the newest updates. This helps make sure you're working from the same files as all other developers.