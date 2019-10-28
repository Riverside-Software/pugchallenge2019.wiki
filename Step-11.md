## Pull requests (part 2)

Your job as a code reviewer is to verify that code does what it is expected to do, that it is automatically tested, and that it matches the coding standards.

### Only for the code reviewer

* Open the pull request that has been assigned to you. An email should have been sent, but if you don't have access to your emails, you'll find it [here](https://github.com/Riverside-Software/pugchallenge2019/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc.). The main view of the pull request presents the discussion and if checks were successful or not. The first thing a code reviewer wants to know is if the build is successful:

[[img/Step11Img01.png]]

* Then the code reviewer has to review the code, and can comment on any section:

[[img/Step11Img02.png]]

* Back on the first tab, click on the "Details" link (next to the Jenkins check). The Jenkins build page is opened:

[[img/Step11Img03.png]]

* Test results can be seen by clicking on the "Test Result" link; the code reviewer should never validate a pull request which has unit test failures.

[[img/Step11Img04.png]]

* Code analysis is also executed in the pipeline, and the outcome can also be seen in Jenkins:

[[img/Step11Img05.png]]

* Click on the OK button next to "DataDigger" ; the branch analysis page is opened:

[[img/Step11Img06.png]]

* Navigate through the code

### Back to the developer

* Push two separate commits to the central repository, and wait for Jenkins to trigger the build
  * First commit with invalid code (which doesn't compile) : this has to trigger a build failure in Jenkins
  * Second commit with a quality issue (such as a dot comment) : this has to trigger a quality gate failure in Jenkins

🚀🚀🚀 Jump to [Step 12](https://github.com/Riverside-Software/pugchallenge2019/wiki/Step-12) !!! 🚀🚀🚀