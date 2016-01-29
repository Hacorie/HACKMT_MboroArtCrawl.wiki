We are going to be using forks and pull-requests in this project to add a bit of order, sanity, and peer-review to our work.

In order to accomplish this, **please do not clone this repo directly**.

Instead, go to this repo in GitHub and click the "fork" button near the top right and fork it to your account. This will clone a copy of the repo under your own GitHub account; this will allow you the ability to edit and test code in an environment you can control, until it's ready to be merged with the "clean" codebase.

1. Click the fork button in the top right of this repository's main page. (https://github.com/Hacorie/MTHACK_MboroArtCrawl/)
2. Open up a terminal and type the following command.
```
$ git clone git@github.com:{your-github-name}/MTHACK_MboroArtCrawl.git
```
3. Change Directory to where you cloned your copy of the repository.
4. Add the original repo as a remote to your own (below we call it "upstream", but the name is of your choosing).
```
$ git remote -v
origin  git@github.com:{your-github-name}/MTHACK_MboroArtCrawl.git (fetch)
origin  git@github.com:{your-github-name}/MTHACK_MboroArtCrawl.git (push)
$ git remote add upstream git@github.com:Hacorie/MTHACK_MboroArtCrawl.git
$ git remote -v
origin  git@github.com:{your-github-name}/MTHACK_MboroArtCrawl.git (fetch)
origin  git@github.com:{your-github-name}/MTHACK_MboroArtCrawl.git (push)
upstream    git@github.com:Hacorie/MTHACK_MboroArtCrawl.git (fetch)
upstream    git@github.com:Hacorie/MTHACK_MboroArtCrawl.git (push)
$
```
The above "remotes" give you the ability to push and pull code to/from multiple repos. 
5. Stay in sync with changes from the upstream FireflyLogic/Hacorie/MTHACK_MboroArtCrawl like so...
```
$ git fetch upstream
From github.com:Hacorie/MTHACK_MboroArtCrawl
* [new branch]      master     -> upstream/master
$ git checkout develop
Already on 'develop'
$ git merge upstream/develop
Already up-to-date.
$
```
Locally keep "develop" and "master" clean, and work in a feature branch. In the example below our feature branch will be named "abc123".
6. Creating the branch is as easy as running the commands below:
```
$ git checkout develop
$ git fetch upstream
$ git merge upstream/develop
$ git checkout -b abc123
```
7. Do your work, and when ready, push the branch up to your own repo with the following:
```
$ git add {files you want to commit}
$ git commit -m "{your helpful message here}"
$ git fetch upstream
$ git rebase upstream/develop
$ git push origin abc123
```
8. When you are ready for the rest of the team to get your changes go to the repo in GitHub (your fork located at 'github.com/{your-github-name}/MTHACK_MboroArtCrawl'), select your "abc123" branch, and click "Pull Request".
9. Someone (other than yourself) will review your pull request by either talking with you directly or commenting on the Pull Request(PR). Working code will be merged into the codebase; Code that is either broken or results in noticed side-effects, please fix the changes and push your new changes. The PR will be updated automatically once you push your changes to your remote branch again.
10. For good house-keeping you will likely want to remove your feature branch after your pull request has been accepted (or if it was rejected and you have abandoned all hope). To do this, the following will delete both your remote and local branch:
```
$ git push origin :abc123
$ git checkout master
$ git branch -D abc123
```