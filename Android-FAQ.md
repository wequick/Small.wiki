1. 插件是否一定得内置到APK中，如果一定要内置，那这个框架仅仅是为了开发工程中解耦？
  
  > 内置是为了首次启动更快，如果不内置也行，可以在启动页下载插件。

2. 目前开源的插件开发框架有很多，Small 跟这些框架的区别是什么，优缺点呢？
  1. 百度工程师开发的 [Dynamic-load-apk][1] 
  2. melbcat开源的 [Direct-Load-apk][2]
  3. limpoxe开源的 [Android-Plugin-Framework][3]
  4. bunnyblue开源的 [ACDD][4]
  5. 携程工程师开发的 [DynamicAPK][5]
  6. 360工程师开发的 [DroidPlugin][6]
   
  > 
  1. dynamic-load-apk使用代理的方式实现Activity生命周期，插件中不能用this，不够透明；
  2. Direct-Load-apk对dynamic-load-apk进行了改进，支持this。但也是用代理Activity，实现较为繁琐；
  3. Android-Plugin-Framework是一个相对完整的框架，但资源分区方案还不够理想，不支持加载.so插件；
  4. ACDD 使用了osgi，没有细看。。坑点是资源分区要使用修改aapt源码再重新编译的方案；
  5. DynamicAPK 坑点：修改aapt源码，不支持.so插件；
  6. DroidPlugin支持对完整apk的动态加载，但是没有关于非独立插件的加载（资源分区要复杂得多）；
  7. 这些框架似乎都不支持AppCompat包（但这很重要，材料设计的Design包等都依赖AppCompat）；
  8. Small的开发其实是跟随1、2、3走过来的。从实际场景出发，基于“轻量、透明、极小化、跨平台”的理念：
    * 把核心代码量控制在了一个文件([ApkBundleLauncher][7])500行以内
    * 不修改aapt源码，实现了资源id PP段的再分配（原理见[Dynamic load resources](Android-dynamic-load-resources)）
    * 通过对aapt生成的二进制文件的后期加工，最大化分离无用的资源，使得插件包最小达到4k左右
    * 支持对本地化网页进行插件打包，实现跨平台

3. 目前大多插件框架对Service的支持不太好，Small是否支持，支持度怎么样。

  > 支持动态加载，不支持动态注册。实际场景中，Service的更新频度较低，注册可以预埋在宿主的manifest文件中。

4. 插件与宿主必须运行在同一个进程吗？ 是否支持插件运行在单独的进程中。

  > 在同一个进程。

5. 当插件与宿主共有一个控件时(比方说自己写了一个下拉刷新的控件)，开发过程中是不是要插件和宿主里面都含有这个控件？
   同样，是否允许插件访问宿主的资源(比如说res)以及数据(SharedPreferences中的数据)。

  > 插件中所有的公共资源、类将会被分离。宿主、各个插件之间的资源可以互相访问，支持SharedPreferences，完全透明。

6. 动态加载dex，为何不会出现pre-verified异常？
  
  > 如果你认识到这个问题，说明你已经有热补丁的原理基础。首先出现这个问题的充分条件：<br/>
  > &nbsp;&nbsp;&nbsp;&nbsp;(1) 一个“独善其身”的class.dex（所有的类引用都在本dex内，没有跨dex调用）<br/>
  > &nbsp;&nbsp;&nbsp;&nbsp;(2) 热补丁patch.dex包含(1)中的某个类<br/>
  > &nbsp;&nbsp;&nbsp;&nbsp;(3) 类加载器的dexElements同时包含了(1)跟(2)<br/>
  > 但是很遗憾，我们并不满足(1)。所有的插件并非独立的，或多或少依赖于宿主包或者公共库，难以“独善其身”，无法被打上[CLASS_ISPREVERIFIED](https://android.googlesource.com/platform/dalvik.git/+/51801371a9b0f829303d326a2300518177dde3e8/vm/oo/Resolve.cpp)标签。

7. 为什么我能编译通过，但是Android Studio IDE里一堆红色错误提示？

  > IDE认的是Debug模式下的代码，找不到便会出现红色错误。解决方法：Build->Clean

8. 能不能下载插件？

  > 正在开发中。

### 致谢
感谢以下开发者的提问：

* [likebamboo](https://github.com/likebamboo) （1-5）

### 更多问题？

<a target="_blank" href="http://shang.qq.com/wpa/qunwpa?idkey=d9b57f150084ba4b30c73d0a2b480e30c99b8718bf16bb7739af740f7d1e21f3"><img border="0" src="http://pub.idqqimg.com/wpa/images/group.png" alt="快客 - Small Android" title="快客 - Small Android"></a>

> QQ群链接无法使用的手动加 **374601844**，验证填写你是从何得知Small的，如qq, csdn, github, 朋友推荐。<br/> 进群改备注：如_“福州-GalenLin”_。

[1]: https://github.com/singwhatiwanna/dynamic-load-apk
[2]: https://github.com/melbcat/Direct-Load-apk
[3]: https://github.com/limpoxe/Android-Plugin-Framework
[4]: https://github.com/bunnyblue/ACDD
[5]: https://github.com/CtripMobile/DynamicAPK
[6]: https://github.com/Qihoo360/DroidPlugin
[7]: https://github.com/wequick/Small/blob/master/Android/aar-small/src/main/java/net/wequick/small/ApkBundleLauncher.java