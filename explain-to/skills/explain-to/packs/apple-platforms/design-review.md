# 设计评审与框架落地

「像套壳」「做得像 Mac」「这个控件合不合 Apple HIG」都应先落到具体屏幕和用户任务。确认目标系统及版本、输入方式、框架和现有设计，再沿用户从进入界面到完成或取消的路径检查。局部改动只查相关组件和状态。完整评审先看阻断任务的无障碍和操作问题，再看平台惯例、视觉层级、反馈和文案。[Apple 设计原则](https://developer.apple.com/design/human-interface-guidelines/design-principles) · [平台交互](design.md)

**给 AI**　指出哪一步出现什么问题、影响谁、依据来自哪一条指南或项目约定，以及在现有框架里改哪里、怎样验收。截图可看信息层级、控件位置和文案。判断实际对比度时读颜色及背景值，判断命中区域时查布局或测量交互区域。键盘焦点、读屏、大字号和减少动态效果等行为按相关性在运行态验证。代码评审附上文件和行号，说明代码对应的界面状态。找不到或无法复现的行为列作待验证项。[Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)

**给人**　先说用户在哪一步卡住，再说修完会怎样。需要引用 HIG 时链接具体页面，说明项目采用的是系统要求、平台建议还是团队自己的设计判断。视觉方向从用户最常做的操作和真实内容出发，明确该突出哪一项、哪些动作适合沿用系统惯例。

## 放回项目实际用的框架

| 场景 | 先核对的实现 |
| --- | --- |
| SwiftUI、UIKit、AppKit | 检查现有导航、菜单、工具栏和系统控件能否满足任务，再决定自定义范围。桌面检查命令作用于哪个窗口或选中项。 |
| Flutter、React Native | 分别检查 iOS 和 Android 的返回、标签栏和弹层。使用可用窗口宽度和安全区，跟随系统字体缩放。用当前组件和依赖版本核对 VoiceOver 的可达性与命名。 |
| Tauri、Electron | 核对应用菜单、快捷键、标题栏和窗口控制来自宿主还是 Web 层。网页区域仍要检查焦点顺序、语义及窄窗口布局，涉及系统能力时落实到宿主提供的 API。 |

## 按涉及的功能查证

- **Liquid Glass**　先看系统工具栏、标签栏和侧栏是否已提供所需效果。确需自定义时，把玻璃效果用在需要与内容区分的控件层，检查滚动内容经过下方时的可读性、明暗外观和减少透明度。Flutter 或 Web 的模糊效果按实际渲染验收。[Materials](https://developer.apple.com/design/human-interface-guidelines/materials) · [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)
- **iPhone Duo 与可变宽度**　涉及双屏或折叠状态时，定位固定宽度、按机型选择布局、硬贴边的自绘工具栏和浮层。根据窗口尺寸或 size class 布局，并检查安全区、保留区域和选择状态。按目标 SDK 覆盖外屏、内屏、部分折叠及适用的分屏状态，记录实际用到的模拟器或设备。[Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo)
- **Apple Pay**　沿结账入口追到真正渲染的支付按钮，包含应用打开的网页。看到自绘按钮或第三方图标时，先区分支付按钮和支付方式标识，再核对原生 PassKit、支付 SDK 或 Apple 提供的 Web 按钮，以及官方标识的使用要求。[Apple Pay HIG](https://developer.apple.com/design/human-interface-guidelines/apple-pay) · [App Store Review Guidelines §4.9](https://developer.apple.com/app-store/review/guidelines/#apple-pay)

设计评审、框架术语和代码检查方法改编自 Peilin Wu 的 `apple-design-skill`。Apple 的指南以各条官方链接为准。[上游修订 ab027f0](https://github.com/dickwu/apple-design-skill/tree/ab027f02f51572fcf494cbc182dd26b888a1d2bd) · [MIT 许可](apple-design-skill-LICENSE)
