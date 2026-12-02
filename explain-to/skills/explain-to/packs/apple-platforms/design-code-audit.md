# 设计相关代码检查

从用户实际走到的界面倒查组件和运行条件，包含 App 打开的结账、登录或设置网页。按相关主题搜索下表线索，再读组件、调用点和条件分支，确认对应的实际界面。记录文件和行号、目标平台、受影响的状态、指南章节及修改后的验收路径。

## Apple Pay

沿支付入口辨别实际发起支付的按钮、表示支付方式的标识和普通文字。按审核指南第 4.9 条对照 Apple Pay HIG 和官方品牌规范，分别核对按钮与标识的来源、可用条件、尺寸及留白。[Apple Pay HIG](https://developer.apple.com/design/human-interface-guidelines/apple-pay) · [Apple Pay Marketing Guidelines](https://developer.apple.com/apple-pay/marketing/) · [App Store Review Guidelines 第 4.9 条](https://developer.apple.com/app-store/review/guidelines/#apple-pay)

| 搜索线索 | 核对与替换 |
| --- | --- |
| `U+F8FF`、`fa-apple-pay`、`fa-cc-apple-pay`、`siApplepay`、手绘 SVG 或自带的 `apple-pay` 图片 | 查它是不是第三方重绘的 Apple 标志或支付标识。支付标识用 Apple 分发的原始资源，按当前指南核对高度、比例、留白和并列位置。查看 `filter`、`transform`、`object-fit`、圆角、阴影等样式对成品的影响。 |
| 带 Apple Pay 字样或图形的普通 `button`、`Pressable`、`TouchableOpacity`、`ElevatedButton`、`UIButton` | 确认实际渲染来源。SwiftUI 用 PassKit 的 `PayWithApplePayButton`，UIKit 或 AppKit 用 `PKPaymentButton`。Web 查 Apple 提供的 `<apple-pay-button>` 或官方 CSS 用法。Flutter 查支付 SDK 的原生按钮，例如 `pay` 包里的 `ApplePayButton`。React Native 查依赖是否真正渲染平台按钮，例如 Stripe 的 `PlatformPayButton`。 |
| `ApplePay`、`Apple pay`、翻译过的名称，或用苹果图形替代正文里的 Apple | 用官方拼写检查文本。支付选项和其他方式并列时，区分全是文字的选项列表与使用品牌标识的列表。 |
| 按钮受商品规格、支付能力或浏览器条件隐藏，或者在狭窄窗口低于正常可用区域 | 分别测试可使用和不可使用 Apple Pay 的设备，以及商品条件未满足时官方指南要求的反馈。用同一结账页面核对按钮尺寸、位置和其他支付方式。 |

Apple Pay HIG 对基本款按钮的最小尺寸给出 100 × 30 pt，对 `Buy with Apple Pay` 等带动作名称的按钮给出 140 × 30 pt，并将最小留白写为按钮高度的十分之一。按实际按钮类型和本地化文本核对最新表格。设备支持支付但商品规格尚未选好时，检查点击后的补选提示。源码审查还应检查 WebView、系统浏览器或外部结账页最后加载的版本，用实际结账页面及设备条件举证。[Apple Pay HIG](https://developer.apple.com/design/human-interface-guidelines/apple-pay)

## Liquid Glass

| 搜索线索 | 核对与替换 |
| --- | --- |
| `glassEffect`、`UIGlassEffect`、`NSGlassEffectView`、`BlurView`、`BackdropFilter`、`backdrop-filter` | 查效果落在工具栏/浮动控件还是列表行、卡片或内容背景。内容需要层次时按语义选标准材质。自定义玻璃靠得很近时核对是否需要容器及整体过渡。 |
| `.clear`、`.glassProminent`、`prominentGlass()` 或整排自定义着色 | 核对透明材质是否配合适合的媒体背景，突出样式是否确实对应主操作。测静止时及滚动经过不同背景时的标签可读性。 |
| `toolbarBackground`、自定义 `UIBarAppearance`、贴底导航栏或不透明的固定条 | 确认代码是否覆盖系统材质、滚动边缘或默认工具栏位置。检查系统版本，分别走浅色、深色、减少透明度及增大对比度。 |
| `UIDesignRequiresCompatibility` | 查各 target 最终产物的 Info.plist、构建 SDK 和实际系统外观。按 Apple 对该兼容键的有效范围决定迁移及验证计划。 |

[Liquid Glass 外观与框架检查](design-liquid-glass.md) · [UIDesignRequiresCompatibility](https://developer.apple.com/documentation/bundleresources/information-property-list/uidesignrequirescompatibility)

## iPhone Duo 与可变宽度

| 搜索线索 | 核对与替换 |
| --- | --- |
| `.frame(width: 390)`、`UIScreen.main.bounds`、`userInterfaceIdiom`、`Dimensions.get('screen')` | 看是不是拿物理屏幕宽度或机型当布局开关。SwiftUI/UIKit 查看 size class、安全区和布局边距。Flutter/React Native 用实际容器或窗口宽度决定导航和分栏。 |
| `CupertinoTabBar`、`BottomNavigationBar`、JavaScript tab navigator、自绘底栏或强设位置的系统栏 | 检查当前依赖能否随设备姿态调整方向、位置和操作入口。尽量沿用系统设置的栏位。对自绘栏逐个验证宽窄、折叠及分屏时的可达性。 |
| 工具栏用 `Spacer()`、固定占位或自绘省略号实现分组和溢出 | 查项目 SDK 的 `ToolbarItemGroup`、`UIBarButtonItemGroup`、`ToolbarOverflowMenu` 或 `additionalOverflowItems`。使用符号和可访问标题，核对常用命令的可见优先级。 |
| 浮层、固定网格、并排排列的子视图或强制方向 | 测摄像头和折叠处的保留区域，按 SDK 检查 `ReservedRegion`、`ArrangementView` 或 UIKit 对应 API。重要信息和动作保持可达，布局切换保留选择和任务进度。 |

按 Xcode Device Hub 或可用设备走外屏、内屏、部分折叠、分屏等适用姿态，记录窗口大小、当前记录、工具栏位置和任务完成情况。对系统只在新 SDK 或部分机型提供的能力核对可用性并验证现有兼容路径。[Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo) · [Device Hub](https://developer.apple.com/documentation/xcode/device-hub) · [上游代码检查表](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/code-audit.md)
