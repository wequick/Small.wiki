Android classes are loaded by [DexClassLoader][DexClassLoader], 
but it only supports for loading files with extensions ".dex", ".jar", ".zip" and ".apk".

For support ".so" file which can be automatic built in android application storage, we reflect on host class loader, and expands it's **dexPathList**.

[DexClassLoader]: https://android.googlesource.com/platform/libcore-snapshot/+/ics-mr1/dalvik/src/main/java/dalvik/system/DexClassLoader.java
