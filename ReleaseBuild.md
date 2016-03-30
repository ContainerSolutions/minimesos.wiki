In order to release minimesos execute
```
./gradlew release -PgithubAuthToken=<GITHUB AUTHENTICATION TOKEN> -PawsMinimesosOrgApiKey=<AWS API KEY for minimesos.org update>
```
, where 
* `<GITHUB AUTHENTICATION TOKEN>` is GitHub authentication token, which is used to create new release, and
* `<AWS API KEY for minimesos.org update>` is API KEY for triggering minimesos.org update build on AWS

**Settings**

* Next version of the project (the version, which will be used by the release build) should be written in `gradle.properties` file. 
* Between two releases, content of `bin/minimesos` refers to `latest` image of minimesos

**Changes in GIT content**

`./gradlew release` will result is two GIT commits:

![image](https://cloud.githubusercontent.com/assets/4749332/13992401/40724c52-f11c-11e5-8479-00787a784eeb.png)

The first commit updates `bin/minimesos` script

![image](https://cloud.githubusercontent.com/assets/4749332/13992481/8dca20ba-f11c-11e5-9106-18744147045c.png)

After that the code is tagged. The second commit happens after the code is tagged and it reverts update in `bin/minimesos` and sets new version in `gradle.properties`

![image](https://cloud.githubusercontent.com/assets/4749332/13992533/be9ae760-f11c-11e5-88d5-65daeaff41e6.png)

**Other Release Build Updates**

The build also tags and pushes `minimesos` image to Docker Hub
```
Pushing containersol/minimesos:0.9.2 docker image to Docker Hub...
Pushing containersol/minimesos:latest docker image to Docker Hub...
```

**Implementation Details**

`net.researchgate.release` Gradle plugin is used to orchestrate the build. Applying this plugin adds the following tasks (in the order of their execution)

* release - Verify project, release, and update version to next.
* createScmAdapter - Finds the correct SCM plugin
* initScmAdapter - Initializes the SCM plugin
* checkCommitNeeded - Checks to see if there are any added, modified, removed, or un-versioned files.
* checkUpdateNeeded - Checks to see if there are any incoming or outgoing changes that haven't been applied locally.
* unSnapshotVersion - Removes "-SNAPSHOT" from your project's current version.
* confirmReleaseVersion - Prompts user for this release version. Allows for alpha or pre releases.
* checkSnapshotDependencies - Checks to see if your project has any SNAPSHOT dependencies.
* runBuildTasks - Runs the build process in a separate gradle run.
* beforeReleaseBuild - Runs immediately before the build when doing a release
* afterReleaseBuild - Runs immediately after the build when doing a release
* preTagCommit - Commits any changes made by the Release plugin - eg. If the unSnapshotVersion tas was executed
* createReleaseTag - Creates a tag in SCM for the current (un-snapshotted) version.
* updateVersion - Prompts user for the next version. Does it's best to supply a smart default
* commitNewVersion - Commits the version update to your SCM

Minimesos specific tasks are attached to some of these tasks as their dependencies. Most of these tasks are implemented by executing shell commands