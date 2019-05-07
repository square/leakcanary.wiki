## THIS PAGE IS DEPRECATED, SEE RECIPES [HERE](https://github.com/square/leakcanary#Recipes)

* [Watching objects with a lifecycle](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#watching-objects-with-a-lifecycle)
* [Using the no-op dependency](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#using-the-no-op-dependency)
* [Icon and label](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#icon-and-label)
* [Stored heap dumps](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#stored-heap-dumps)
* [Uploading to a server](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#uploading-to-a-server)
* [Ignoring specific references](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#ignoring-specific-references)
* [Not watching specific activity classes](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#not-watching-specific-activity-classes)
* [Toggling LeakCanary on and off at runtime](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#toggling-leakcanary-on-and-off-at-runtime)
* [Running LeakCanary in instrumentation tests](https://github.com/square/leakcanary/wiki/Customizing-LeakCanary#running-leakcanary-in-instrumentation-tests)

# Watching objects with a lifecycle

In your application, you may have other objects with a lifecycle, such as fragments, services, Dagger components, etc. Use a `RefWatcher` to watch instances that should be garbage collected:

```java
RefWatcher refWatcher = LeakCanary.installedRefWatcher();

// We expect schrodingerCat to be gone soon (or not), let's watch it.
refWatcher.watch(schrodingerCat);
```

# Using the no-op dependency

The `leakcanary-android-no-op` dependency for release builds only contains the `LeakCanary` and `RefWatcher` class. If you start customizing LeakCanary, you need to make sure that the customization happens only in debug build, since it will likely reference classes that do not exist in the `leakcanary-android-no-op` dependency.

Let's say your release build declares an `ExampleApplication` class in `AndroidManifest.xml`, and your debug build declares a `DebugExampleApplication` that extends `ExampleApplication`.

In your shared sources:

```java
public class ExampleApplication extends Application {

  @Override public void onCreate() {
    super.onCreate();
    if (LeakCanary.isInAnalyzerProcess(this)) {
      // This process is dedicated to LeakCanary for heap analysis.
      // You should not init your app in this process.
      return;
    }
    installLeakCanary();
  }

  protected void installLeakCanary() {
    // no-op, LeakCanary is disabled in production.
  }
}
```

In your debug sources:

```java
public class DebugExampleApplication extends ExampleApplication {
  @Override protected void installLeakCanary() {
    // Build a customized RefWatcher
    LeakCanary.refWatcher(this)
      .watchDelay(10, TimeUnit.SECONDS)
      .buildAndInstall();
  }
}
```

That way, your release code will contain no reference to LeakCanary other than the two empty classes that exist in the `leakcanary-android-no-op` dependency.

# Icon and label

`DisplayLeakActivity` comes with a default icon and label, which you can change by providing `R.mipmap.leak_canary_icon` and `R.string.leak_canary_display_activity_label` in your app:

```
res/
  mipmap-hdpi/
    leak_canary_icon.png
  mipmap-mdpi/
    leak_canary_icon.png
  mipmap-xhdpi/
    leak_canary_icon.png
  mipmap-xxhdpi/
    leak_canary_icon.png
  mipmap-xxxhdpi/
    leak_canary_icon.png
   mipmap-anydpi-v26/
     leak_canary_icon.xml
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <string name="leak_canary_display_activity_label">MyLeaks</string>
</resources>
```

# Stored heap dumps

LeakCanary saves up to 7 heap dumps. To change that:

```java
public class DebugExampleApplication extends ExampleApplication {
  @Override protected void installLeakCanary() {
    RefWatcher refWatcher = LeakCanary.refWatcher(this)
      .maxStoredHeapDumps(42)
      .buildAndInstall();
  }
}
```

# Uploading to a server

You can change the default behavior to upload the leak trace and heap dump to a server of your choosing.

Create your own `AbstractAnalysisResultService`. The easiest way is to extend `DisplayLeakService` in your debug sources:

```java
public class LeakUploadService extends DisplayLeakService {
  @Override protected void afterDefaultHandling(HeapDump heapDump, AnalysisResult result, String leakInfo) {
    if (!result.leakFound || result.excludedLeak) {
      return;
    }
    if (result.leakFound) {
      uploadLeakToServer(result, leakInfo);
    }
  }

  private void uploadLeakToServer(AnalysisResult result, String leakInfo) {
    // TODO Upload result to server
  }
}
```

You can translate leak traces to fake exceptions with `AnalysisResult.leakTraceAsFakeException()` and upload them to a crash reporting backend. Here's how you could do it with [Bugsnag](https://www.bugsnag.com/):

```java
public class LeakUploadService extends DisplayLeakService {

  @Override protected void afterDefaultHandling(HeapDump heapDump, AnalysisResult result, String leakInfo) {
    if (!result.leakFound || result.excludedLeak) {
      return;
    }
    if (result.leakFound) {
      uploadLeakToServer(result, leakInfo);
    }
  }

  private void uploadLeakToServer(AnalysisResult result, String leakInfo) {
    Client bugsnagClient = new Client(getApplication(), "YOUR_BUGSNAG_API_KEY", false);
    bugsnagClient.setSendThreads(false);
    bugsnagClient.beforeNotify(error -> {
      // Bugsnag does smart grouping of exceptions, which we don't want for leak traces.
      // So instead we rely on the SHA-1 of the stacktrace, which has a low risk of collision.
      String stackTraceString = Logs.getStackTraceString(error.getException());
      String uniqueHash = Strings.createSHA1Hash(stackTraceString);
      error.setGroupingHash(uniqueHash);
      return true;
    });

    MetaData metadata = new MetaData();
    metadata.addToTab("LeakInfo", "LeakInfo", leakInfo);
    bugsnagClient.notifyBlocking(result.leakTraceAsFakeException(), Severity.ERROR, metadata);
  }
}
```

Next, you need to specify the listener service class in LeakCanary:

```java
public class DebugExampleApplication extends ExampleApplication {
  @Override protected void installLeakCanary() {
    RefWatcher refWatcher = LeakCanary.refWatcher(this)
      .listenerServiceClass(LeakUploadService.class);
      .buildAndInstall();
  }
}
```

Don't forget to register the service in your debug `AndroidManifest.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    >
  <application android:name="com.example.DebugExampleApplication">
    <service android:name="com.example.LeakUploadService" />
  </application>
</manifest>
```

# Ignoring specific references

You can create your own version of `ExcludedRefs` to ignore specific references that you know are causing leaks but you still want to ignore:

```java
public class DebugExampleApplication extends ExampleApplication {
  @Override protected void installLeakCanary() {
    ExcludedRefs excludedRefs = AndroidExcludedRefs.createAppDefaults()
        .instanceField("com.example.ExampleClass", "exampleField")
        .build();
    RefWatcher refWatcher = LeakCanary.refWatcher(this)
      .excludedRefs(excludedRefs)
      .buildAndInstall();
  }
}
```

# Not watching specific activity classes

By default, LeakCanary watches all activities. You can customize the installation steps to do something different instead, for example ignoring leaks of a certain type of activity:

```java
public class DebugExampleApplication extends ExampleApplication {
  @Override protected void installLeakCanary() {
    RefWatcher refWatcher = LeakCanary.refWatcher(this)
      .watchActivities(false)
      .buildAndInstall();
    registerActivityLifecycleCallbacks(new ActivityLifecycleCallbacks() {
      public void onActivityDestroyed(Activity activity) {
        if (activity instanceof ThirdPartyActivity) {
            return;
        }
        refWatcher.watch(activity);
      }
      // ...
    });
  }
}
```

# Toggling LeakCanary on and off at runtime

Customize how the RefWatcher is created, and provide it with a HeapDumper that will sometimes do a no-op.

 ```java
public class DebugExampleApplication extends ExampleApplication {

  TogglableHeapDumper heapDumper;

  @Override protected void installLeakCanary() {
    LeakDirectoryProvider leakDirectoryProvider =
        LeakCanaryInternals.getLeakDirectoryProvider(context);
    AndroidHeapDumper defaultDumper = new AndroidHeapDumper(context, leakDirectoryProvider);
    heapDumper = new TogglableHeapDumper(defaultDumper);
    RefWatcher refWatcher = LeakCanary.refWatcher(this)
      .heapDumper(heapDumper)
      .buildAndInstall();
  }

  public static class TogglableHeapDumper implements HeapDumper {
    private final HeapDumper defaultDumper;
    private boolean enabled = true;

    public TogglableHeapDumper(HeapDumper defaultDumper) {
      this.defaultDumper = defaultDumper;
    }

    public void toggle() {
      enabled = !enabled;
    }

    @Override public File dumpHeap() {
      return enabled? defaultDumper.dumpHeap() : HeapDumper.RETRY_LATER;
    }
  }
}
```

# Running LeakCanary in instrumentation tests

LeakCanary can detect leaks in instrumentation tests thanks to [InstrumentationLeakDetector](https://github.com/square/leakcanary/blob/master/leakcanary-android-instrumentation/src/main/java/com/squareup/leakcanary/InstrumentationLeakDetector.java).

Add the `leakcanary-android-instrumentation` dependency to your instrumentation tests:

```
androidTestImplementation "com.squareup.leakcanary:leakcanary-android-instrumentation:${leakCanaryVersion}"
```

Install the RefWatcher dedicated to instrumentation tests in your test application:

```java
public class InstrumentationTestExampleApplication extends DebugExampleApplication {
  @Override protected void installLeakCanary() {
    InstrumentationLeakDetector.instrumentationRefWatcher(this)
      .buildAndInstall();
  }
}
```

Add the dedicated run listener to `defaultConfig` in your `build.gradle`:

```
android {
  defaultConfig {
    // ...

    testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    testInstrumentationRunnerArgument "listener", "com.squareup.leakcanary.FailTestOnLeakRunListener"
  }
}
```

Run the instrumentation tests:

```
./gradlew leakcanary-sample:connectedCheck
```

You can extend `FailTestOnLeakRunListener` to customize the behavior.