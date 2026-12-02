---
description: Apple 平台应用开发与系统集成。适用于 macOS、iOS、iPadOS、watchOS、tvOS、visionOS 的交互、HIG 评审与界面改版、原生与跨平台实现、设备验收、签名、公证与上架需求。
directions: [input, output]
---

# Apple 应用开发

**给 AI**　把「苹果全家桶」「做得原生一点」「退到后台还要跑」「这个包别人打不开」拆成用户要完成的任务、发生的平台和可观察的结果。先从项目确认受影响的 target、最低系统版本和实际运行或安装方式。信息缺口影响选型时，把它留作核对项。多端需求按平台说清共用的业务行为，以及应随设备改变的窗口、导航、输入方式和系统能力。

**给人**　从设备上的体验讲起。解释权限时说明用户从哪里授权、拒绝后还能做什么。解释失败时给出发生的版本、安装渠道和可见现象，举证到实际覆盖的阶段，例如「模拟器能打开首页」「真机收到推送」「下载的 DMG 通过 Gatekeeper 并启动」。

| 问题 | 按需查阅 |
| --- | --- |
| 「像个 Mac App」「iPad 多开两个窗口」「电视上遥控器选不到」 | [平台交互、无障碍与本地化](design.md) |
| 「像网页套了个壳」「按 Apple HIG 审一下」「这页太像模板」 | [设计评审与改版](design-review.md) |
| 「搜一下项目里哪里画了 Apple Pay 按钮」「折起来工具栏还挡着」 | [设计相关代码检查](design-code-audit.md) |
| 「Flutter 怎么做这种标签栏」「在 WebView 里怎么做玻璃栏」 | [跨框架控件对照](design-cross-platform.md) · [Liquid Glass](design-liquid-glass.md) |
| 「设置页想用 Aqua 风格」「这个侧栏按哪篇规范」 | [Apple 设计史与复古设计](design-heritage.md) · [HIG 主题索引](hig-index.md) |
| 「锁屏也要更新」「手表离开手机还能用」「点小组件打开这条记录」 | [生命周期与系统集成](integrations.md) |
| 「搜快一点就显示旧结果」「换手机有数据，离线改的呢」「升级后旧数据打不开」 | [Swift 并发、状态与数据](swift-and-data.md) |
| 「我这台能编」「真机上卡住」「最低版本还支持吗」 | [Xcode 构建、测试与性能](build-and-test.md) |
| 「选过文件夹，重启又没权限」「加 SDK 对隐私申报有什么影响」 | [权限、沙盒与隐私](permissions-and-privacy.md) |
| 「发给同事装」「官网 DMG 被拦」「什么时候能提审」 | [签名、公证与分发](distribution.md) |

[需求转换与验收案例](case.md)
