iOS组件化基于[Cocoa Touch Framework][ctf]（以下简称CTF）通过[NSBundle][NSBundle]实现。

* CTF首次公开在WWDC2014，要求Xcode6 beta以上版本。
* CTF官方表示支持8.0以上系统，但在6.0、7.0上测试正常。
* 如果你的App包含了CTF，但是**Deployment Target** < 8.0，上传二进制文件到App Store时会报警中断。

受苹果官方限制，如果你的CTF没有签名，将无法实现代码级别更新。

[ctf]: https://developer.apple.com/library/ios/documentation/General/Conceptual/DevPedia-CocoaCore/Framework.html#//apple_ref/doc/uid/TP40008195-CH56-SW1
[NSBundle]: https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSBundle_Class/index.html#//apple_ref/occ/cl/NSBundle

Framework 模式无法上传到App Store。只能应用到企业版
