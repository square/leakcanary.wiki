This is a wiki page for LeakCanary contributors, to document our release process.

* Create a local release branch from `master`
```
git checkout master
git pull
git checkout -b release_1.5
```
* Update `VERSION_NAME` in `build.gradle` (remove `-SNAPSHOT`)
```gradle
VERSION_NAME = "1.5"
```
* Update the `dependencies` sample block in `README.md`
```gradle
 dependencies {
   debugCompile 'com.squareup.leakcanary:leakcanary-android:1.5'
   releaseCompile 'com.squareup.leakcanary:leakcanary-android-no-op:1.5'
   testCompile 'com.squareup.leakcanary:leakcanary-android-no-op:1.5'
 }
```
* Find all commits since the latest tag: https://github.com/square/leakcanary/compare/v1.4...master then update `CHANGELOG.md`
* Commit all local changes
```gradle
git commit -am "Prepare 1.5 release"
```
* Perform a clean build
```
./gradlew clean build`
```
* Create a tag and push it
```
git tag v1.5
git push origin v1.5
```
* Upload the binary to Maven staging repo
* Merge the release branch to master
* Update `VERSION_NAME` in `build.gradle` (increase version and add `-SNAPSHOT`)
```gradle
VERSION_NAME = "1.6-SNAPSHOT"
```

```
git commit -am "Prepare for next development iteration"
```
