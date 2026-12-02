# 平台交互、无障碍与本地化

「原生一点」需要具体到一次操作。先看用户在哪台设备、用什么输入、希望保留什么操作习惯，再选系统提供的组件、样式和交互。设计判断可从 HIG 开始，API 可用范围以对应符号的文档和项目 deployment target 为准。[Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

需要评审截图、现有界面或跨平台实现时，沿用户操作和实际框架定位改法。[设计评审与改版](design-review.md) · [HIG 主题索引](hig-index.md)

## 平台差异

| 平台 | 应写进需求的行为 | 官方指南 |
| --- | --- | --- |
| macOS | 窗口缩放和多窗口、菜单和快捷键、键盘焦点、鼠标与触控板。有文档时确认打开、保存、关闭与恢复的行为，有菜单栏入口时确认主窗口和 Dock 的预期。 | [Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos) |
| iOS | 触摸、系统返回手势、安全区、键盘遮挡、动态字体。验收时走完从进入页面到提交或取消的动作。 | [Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) |
| iPadOS | 窗口变窄后的导航与侧边栏、外接键盘和指针、多窗口的数据与选中项。检查窗口实际可用宽度，设备型号仅用于标明复现环境。 | [Designing for iPadOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados) |
| watchOS | 把任务收敛到抬腕就能扫一眼或快速完成的动作。交代 Digital Crown 的用途，以及哪些操作可在 iPhone 不可达时继续。 | [Designing for watchOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos) |
| tvOS | 远距离可读性、遥控器焦点路径、返回与恢复焦点。明确用户通过方向键能否进出每个可操作区域。 | [Designing for tvOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos) |
| visionOS | 先选窗口、体积或沉浸空间，写清眼动与手势下的目标、空间切换和退出方式。涉及真实尺度、舒适度或沉浸交互时保留设备验收。 | [Designing for visionOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-visionos) |

## 窗口、组件与适配

- 对 macOS 的「关掉」「退出」「开新窗口」分别确认预期。用项目的 `WindowGroup`、`DocumentGroup`、AppKit 窗口或现有入口核对窗口数量、状态归属和恢复方式。把关键命令放到用户能找得到的菜单，说明作用于当前窗口、选中对象还是整个应用。[Windows](https://developer.apple.com/design/human-interface-guidelines/windows) · [Menus](https://developer.apple.com/design/human-interface-guidelines/menus) · [SwiftUI 多窗口示例](https://developer.apple.com/documentation/swiftui/bringing-multiple-windows-to-your-swiftui-app)
- 共享业务规则和数据接口，按目标平台组织导航与窗口。原生 macOS target、Mac Catalyst 和同一个 multiplatform target 都是可选路径。根据现有代码、平台行为、SDK 可用性和分发安排做决定，必要时在 SwiftUI 中接入 AppKit 或 UIKit。[Configuring a multiplatform app](https://developer.apple.com/documentation/xcode/configuring-a-multiplatform-app-target) · [Mac Catalyst](https://developer.apple.com/documentation/uikit/mac-catalyst) · [AppKit](https://developer.apple.com/documentation/appkit) · [UIKit](https://developer.apple.com/documentation/uikit)
- 用当前系统的标准控件、语义颜色和系统符号支持外观变化。针对实际功能核对浅色和深色、选中与不可用状态、图标含义和文本可读性。App 图标的规格按目标平台查。[App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) · [SF Symbols](https://developer.apple.com/sf-symbols/)

## 无障碍与本地化

- 沿任务核对 VoiceOver 能听到的控件名称、值和状态。iOS/iPadOS 等支持动态字体的平台检查大字号下的可操作性，macOS 检查键盘能否完成同一条任务。颜色、图标和动作要能清楚表达错误及选中状态。Accessibility Inspector 能发现常见问题，实际操作仍用 VoiceOver 或对应输入设备走一遍。[Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [Performing accessibility audits for your app](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app)
- 用 String Catalog 管理文案及复数变体，按用户区域格式化数字、日期和金额。选择受影响的语言检查长文本截断、复数、占位参数和从右到左布局，把失败屏幕与操作带进验收。[Localizing and varying text with a string catalog](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog)
