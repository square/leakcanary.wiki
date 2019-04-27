## Dependencies

### Previously

```gradle
dependencies {
  debugImplementation 'com.squareup.leakcanary:leakcanary-android:1.6.3'
  releaseImplementation 'com.squareup.leakcanary:leakcanary-android-no-op:1.6.3'
  // Optional, if you use support library fragments:
  debugImplementation 'com.squareup.leakcanary:leakcanary-support-fragment:1.6.3'
}
```

### Now

```gradle
dependencies {
  debugImplementation 'com.squareup.leakcanary:leakcanary-android:2.0-alpha-1'
}
```

### Worth noting

* The `leakcanary-android-no-op` artifact is gone. If you have compile errors, see below.
* Detection of AndroidX fragments if now automatic if you have the AndroidX fragments dependency.

## Default setup code

### Previously

```java
public class ExampleApplication extends Application {

  @Override public void onCreate() {
    super.onCreate();
    if (LeakCanary.isInAnalyzerProcess(this)) {
      // This process is dedicated to LeakCanary for heap analysis.
      // You should not init your app in this process.
      return;
    }
    LeakCanary.install(this);
    // Normal app init code...
  }
}
```

### Now

There is no more code for default setup.

### Worth noting

* LeakCanary auto installs itself
* LeakCanary analysis now runs in the main process so there is no need to call `LeakCanary.isInAnalyzerProcess()`.

## Retrieve the RefWatcher

### Previously

```kotlin
val refWatcher = LeakCanary.installedRefWatcher()
```

### Now

```kotlin
val refWatcher = LeakSentry.refWatcher
```

## Compile errors because RefWatcher is used in release code

If you were using `RefWatcher` in non debug code, you now get a compile error because the no-op artifact is gone. `RefWatcher` now lives in the `leaksentry` artifact, which is suitable for production. You have two options:

### Option 1. Add `leaksentry` to release builds.

```gradle
dependencies {
  implementation 'com.squareup.leakcanary:leakcanary-sentry:2.0-alpha-1'
}
```

* It will automatically keep weak references on activities, fragments, and any instance you pass to `RefWatcher`.
* It will not trigger heap dumps or anything else that LeakCanary does.
* It's very little code and should have a no impact on your release app.
* You can use it to count how many instances are retained, for instance to add metadata to OutOfMemoryError crashes:

```kotlin
val retainedInstanceCount = LeakSentry.refWatcher.retainedKeys.size
```

### Option 2. Make your own `RefWatcher` interface

```kotlin
// In shared code
interface MaybeRefWatcher {
  fun watch(watchedReference: Any)

  object None : MaybeRefWatcher {
    override fun watch(watchedReference: Any) {
    }
  }
}

// In debug code
class RealRefWatcher : MaybeRefWatcher {
  override fun watch(watchedReference: Any) {
    LeakSentry.refWatcher.watch(watchedReference)
  }
}
```

Use MaybeRefWatcher.None in release code and RealRefWatcher in debug code.

## Public API packages

### Previously

All public APIs were in `com.squareup.leakcanary.*`

### Now

All public APIs are in `leakcanary.*`