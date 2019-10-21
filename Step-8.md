## Promote local changes

* Back in the first Cmder tab, execute `git status` to see the pending changes:

![](https://dl.rssw.eu/Step06Img01.png)

* Two files have to be committed, you can do that with `git add build.xml Jenkinsfile && git commit -m "Build"`

* Then push the changes to the central repository with `git push`

* You should then be able to see your commit in your own fork:

![](https://dl.rssw.eu/Step06Img02.png)
