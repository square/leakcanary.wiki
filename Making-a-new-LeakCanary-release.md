This is a wiki page for LeakCanary contributors, to document our release process.

* Create a release branch based of `master`: `git checkout master && git pull && git checkout -b release_1.5`
* Update `VERSION_NAME` in `build.gradle`:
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

* Make sure it builds: `./gradlew clean build`

* Create a tag