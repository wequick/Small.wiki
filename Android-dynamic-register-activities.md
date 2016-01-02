Android activities are monitored by [Instrumentation][1].

Each activity was started by [Activity][2]'s `startActivityForResult`. (1)
```cpp
public void startActivityForResult(Intent intent, int requestCode, @Nullable Bundle options) {
    if (mParent == null) {
        Instrumentation.ActivityResult ar =
            mInstrumentation.execStartActivity( // Override entry 1
                this, mMainThread.getApplicationThread(), mToken, this,
                intent, requestCode, options);
        ...
    }
}
```
And instantiated by [ActivityThread][3]'s `performLaunchActivity`. (2)
```cpp
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    ...

    Activity activity = null;
    try {
        java.lang.ClassLoader cl = r.packageInfo.getClassLoader();
        activity = mInstrumentation.newActivity( // Override entry 2
                cl, component.getClassName(), r.intent);
        StrictMode.incrementExpectedActivityCount(activity.getClass());
        r.intent.setExtrasClassLoader(cl);
        r.intent.prepareToEnterProcess();
        if (r.state != null) {
            r.state.setClassLoader(cl);
        }
    } catch (Exception e) {
        if (!mInstrumentation.onException(activity, e)) {
            throw new RuntimeException(
                "Unable to instantiate activity " + component
                + ": " + e.toString(), e);
        }
    }
    ...
}
```

To dynamic register activities, we register a stub activity in `AndroidManifest.xml` to cheat (1) to manager the activity life circle for us. And then on (2) restore to the real dynamic activity instance.

So all the things to do is wrapper a instrumentation and replace the host one.

Fake code:
```xml
<!-- Stub Activities -->
<activity android:name=".A.0" android:launchMode="standard"/>
```
```java
ActivityThread thread = currentActivityThread();
Instrumentation base = thread.@mInstrumentation;
Instrumentation wrapper = new InstrumentationWrapper(base);
thread.@mInstrumentation = wrapper;

class InstrumentationWrapper extends Instrumentation {
    public ActivityResult execStartActivity(..., Intent intent, ...) {
        fakeToStub(intent);
        base.execStartActivity(args);
    }

    @Override
    public Activity newActivity(ClassLoader cl, String className, Intent intent) {
        className = restoreToReal(intent, className);
        return base.newActivity(cl, className, intent);
    }
} 

```

[1]: https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/Instrumentation.java
[2]: https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/Activity.java
[3]: https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/ActivityThread.java