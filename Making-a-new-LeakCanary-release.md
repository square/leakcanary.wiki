This is a wiki page for LeakCanary contributors, to document our release process.

* Create a local release branch from `master`
```
git checkout master
git pull
git checkout -b release_1.5
```

* Update `VERSION_NAME` in `gradle.properties` (remove `-SNAPSHOT`)
```gradle
VERSION_NAME = "1.5"
```

* Update the `dependencies` sample block in `README.md`
```gradle
dependencies {
  debugImplementation 'com.squareup.leakcanary:leakcanary-android:1.5'
  releaseImplementation 'com.squareup.leakcanary:leakcanary-android-no-op:1.5'
  // Optional, if you use support library fragments:
  debugImplementation 'com.squareup.leakcanary:leakcanary-support-fragment:1.5'
}
```

* Update `CHANGELOG.md` after checking out all changes:
  * https://github.com/square/leakcanary/compare/v1.4...master
* Take one last look
```
git diff
```

* Commit all local changes
```
git commit -am "Prepare 1.5 release"
```

* Perform a clean build
```
./gradlew clean build
```

* Create a tag and push it
```
git tag v1.5
git push origin v1.5
```

* Make sure you have valid credentials to upload the artifacts

`~/.gradle/gradle.properties`
```
SONATYPE_NEXUS_USERNAME=
SONATYPE_NEXUS_PASSWORD=
```


* Upload the artifacts to Sonatype OSS Nexus

```
./gradlew uploadArchives
```

* Release to Maven Central
  * Login to Sonatype OSS Nexus: https://oss.sonatype.org/
  * Click on **Staging Repositories**
  * Scroll to the bottom, you should see an entry named `comsquareup-XXXX`
  * Check the box next to the `comsquareup-XXXX` entry, click **Close** then **Confirm**
  * Wait a bit, hit **Refresh**, until the *Status* for that column changes to *Closed*.
  * Check the box next to the `comsquareup-XXXX` entry, click **Release** then **Confirm**
* Merge the release branch to master
```
git checkout master
git merge --no-ff release_1.5
```
* Update `VERSION_NAME` in `gradle.properties` (increase version and add `-SNAPSHOT`)
```gradle
VERSION_NAME = "1.6-SNAPSHOT"
```
* Commit your changes
```
git commit -am "Prepare for next development iteration"
```

Wait for the release to be available [on Maven Central](https://repo1.maven.org/maven2/com/squareup/leakcanary/leakcanary-android/).

* Push your changes
```
git push
```
* Go to the [Draft a new release](https://github.com/square/leakcanary/releases/new) page, enter the release name (v1.5) as tag and title, and have the description point to the changelog. You can find the direct anchor URL from the [CHANGELOG page](https://github.com/square/leakcanary/blob/master/CHANGELOG.md).

```
See [CHANGELOG](https://github.com/square/leakcanary/blob/master/CHANGELOG.md#version-162-2018-10-16)
```

* Go to [Milestones](https://github.com/square/leakcanary/milestones), rename the current release to the version just released, and create a new *Next Release* milestone.
* Update the snapshot version [in the FAQ](https://github.com/square/leakcanary/wiki/FAQ#how-do-i-use-the-snapshot-version
).
* Tell your friends, update all of your apps, and tweet the new release. As a nice extra touch, mention external contributions.