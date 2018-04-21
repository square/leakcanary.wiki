A list of things we could do to improve LeakCanary

## Write a Java only sample
Heap dump: https://blogs.oracle.com/sundararajan/entry/programmatically_dumping_heap_from_java

## Make leakcanary core a separate app on google play

Details: [#271](../issues/271)

## Add a sample to upload to a remote crash collection server 

Details: [#384](../issues/384)

## Low memory leak analysis

LeakCanary can crash with OOM errors when analyzing heap dumps.

Details: [#484](../issues/484)

## Alleviate OOMs with manual instructions

Details: [#456](../issues/456)

## Avoid OOMs with separate analyzor app

To get around OOMs, one idea is to have a dedicated app with a large heap that takes care of performing the analysis.

Requirements:
- After the heap dump, LeakCanary checks if the app is installed.
  - If yes, and the heap dump is on external storage, LeakCanary checks if the dedicated app has the external storage permission (can we do that?)
    - If yes, then we start the intent service on the new app. We need to figure out how to serialize the intent data in a compatible way (ie other app can deserialize), and potentially handle future upgrades / compatibility.
    - If no, then we have the dedicated app show a notification to get permission, and we move forward with internal analysis
  - If no, we move forward with internal analysis
- If the internal analysis fails with an OOM, we should show an extra notification to install the 3rd party app. If the device has the play store, we direct the user to the play store. If not, we direct the user to an APK stored on GitHub
- if the dedicated app and the heap dump is in the app folder, then change its permissions to be world readable (? or can we easily give access to only one app?) and then send path to that file.
- The dedicated app will perform the analysis, and then send the result back to the original app. Needs to be passed a pending intent?

## No config out of the box

We could use a ContentProvider to setup LeakCanary early and avoid having to do any conf in the app class: https://firebase.googleblog.com/2016/12/how-does-firebase-initialize-on-android.html

We'd probably want to make it possible to replace the RefWatcher with an updated instance at any point, too.

A nice side effect is that this runs only for the main process.

## Add visual indicator and ability to detect whether objects should be GC'd or not

In the [_Nuking Nasty Memory Leaks_](https://www.youtube.com/watch?v=7A7Uv9ZBE2U) talk, a visual red/green representation is used for leak nodes which we know should have been GC'd or that we know stick around forever. For example, the Application class sticks around forever while views that are detached should probably be GC'd. With some mechanism to detect these common patterns, we should be able to visually indicate this in the leak trace (and in the text) to narrow down the scope of what needs looked at for each leak and offer a quick place to start in the parts that aren't red/green.

## Running LeakCanary in CI

We should contribute back what we do to run LeakCanary in CI.

## Analyze OOMs in released apps

Details: [#257](../issues/257)