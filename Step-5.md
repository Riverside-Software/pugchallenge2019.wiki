## Jenkins pipeline

* Create a new file Jenkinsfile (with a capital J) in the root directory of the application:

![](https://dl.rssw.eu/Step05Img01.png)

* Copy / paste this content:

```
pipeline {
  agent { label 'Node01' }  <=== Use the node matching your team number !!
  options {
    buildDiscarder(logRotator(numToKeepStr:'10'))
    timeout(time: 10, unit: 'MINUTES')
    skipDefaultCheckout()
  }
  stages {
    stage ('Build') {
      steps {
        checkout([$class: 'GitSCM', branches: scm.branches, extensions: scm.extensions + [[$class: 'CleanCheckout']], userRemoteConfigs: scm.userRemoteConfigs])
        withEnv(["DLC=${tool name: 'OpenEdge-12.1', type: 'openedge'}", "JAVA_HOME=${tool name: 'JDK8', type: 'jdk'}"]) {
          bat "%DLC%\\ant\\bin\\ant -DDLC=%DLC% -lib %DLC%\\pct\\pct.jar init build dist"
        }
        archiveArtifacts artifacts: 'target/DataDigger.zip'
      }
    }
  }
}
```

* Validate the syntax with this command line:

```
curl -X POST -u pugchallenge01:pugchallenge01 -F "jenkinsfile=<Jenkinsfile" https://emeapugchallenge.rssw.eu/pipeline-model-converter/validate
```

You should receive this message:
```
Jenkinsfile successfully validated.
```

