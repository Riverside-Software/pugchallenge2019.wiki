## Pull requests

Git is a distributed repository, and this means that it's possible to synchronize your local repository with multiple remote repositories. In order to do some code review, you will work in pairs, one person being the developer and the other being the code reviewer. Just talk to your colleague to assign the roles.

### Only for the code reviewer - Developer should wait until this point is completed

* Declare the central repository with `git remote add upstream https://github.com/Riverside-Software/pugchallenge2019.git`, and verify it has been set correctly with `git remote -v`:

* Fetch the remote commits with `git fetch upstream`:

* Update the master branch with `git checkout -b master upstream/master && git cherry-pick upstream/develop02 && git push origin master`:


## Only for the developer - Code reviewer should wait until a pull request is available

