Android resources are loaded by [AssetManager][1].

While android application launched, it creates an `AssetManager` instance and add resources search paths by `addAssetPath`.

By default, it adds:

1. "/framework/base.apk" - Android base resources (base)
2. "/data/app/*.apk" - The launching apk resources (host)

As we know, android resources are visited by an unique index with format _**0xPPTTNNNN**_.

* _**PP**_ - the resource package id (00-02: system, 7f: application, 03-7e: reserved)
* _**TT**_ - the resource type id (types are 'attr', 'layout', 'string' and etc.)
* _**NNNN**_ - the resource entry id

To avoid id conflicts, the resources id in host and plugins should be partitioned.

There are some way to do this:

1. Create a self-contained asset manager for each plugin.
  - ❌Plugins can not visit to each other.
2. Add all plugins' asset path to one asset manager (the host one).
  1. Arrange the entry ids (_**NNNN**_) by public.xml
    - ⚠️
  2. Arrange the type ids (_**TT**_) by public.xml
    - ⚠️
  3. Arrange the package ids (_**PP**_)
    1. Modify **aapt** source code
      - ⚠️High cost of maintenance.
    2. Modify the products of **aapt**
      - ✅Seamless, and the ability of ultimate slicing.


[1]: https://github.com/android/platform_frameworks_base/blob/master/core/java/android/content/res/AssetManager.java



