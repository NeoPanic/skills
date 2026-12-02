# 跨框架控件对照

先确定交付平台和组件最终由谁渲染。在同一个 Flutter 或 React Native 工程里，iOS 与 Android 的返回、顶部栏、弹层和系统设置可分别使用平台惯例。在 Tauri 或 Electron 中，确认窗口与应用菜单的宿主实现，再检查 WebView 内部的语义、焦点与交互。表内的组件名是定位方向，按项目依赖版本和目标平台核对。

| Apple 指南里的概念 | SwiftUI、UIKit、AppKit | Flutter、React Native | Tauri、Electron |
| --- | --- | --- | --- |
| 顶层标签导航 | SwiftUI `TabView`、`UITabBarController` | Flutter `CupertinoTabScaffold`、依平台评估 `NavigationBar`。React Native 查当前 tab navigator 或原生标签栏 | 保留目的地、当前位置和键盘路径。桌面应用可按任务使用侧栏 |
| 侧栏和分栏 | `NavigationSplitView`、`UISplitViewController`、`NSSplitViewController` | 按可用宽度在单栏与侧栏加详情之间切换，例如 `NavigationRail` 或项目自己的导航容器 | 侧栏和详情区按实际窗口宽度调整。检查拖拽分隔线和跨宽度的选中项 |
| 工具栏与溢出 | `.toolbar`、`UIToolbar`、`NSToolbar` | 查 `CupertinoNavigationBar`、`AppBar` 或 navigator header，按实际支持做适配 | 页面工具栏负责当前内容。应用级命令可由宿主菜单提供 |
| Sheet、popover 和弹窗 | `.sheet`、`.popover`、`UISheetPresentationController`、`NSPopover` | 查 `showCupertinoModalPopup`、`showModalBottomSheet`、React Native `Modal` 或原生组件，测试手势与返回 | 根据任务选原生系统对话框或 Web `dialog`。检查关闭后的焦点恢复和窗口作用域 |
| 语义颜色与字号 | 系统颜色和动态字体样式 | Flutter `CupertinoDynamicColor`、`ThemeData`、`MediaQuery.textScalerOf`。React Native 检查 `useColorScheme`、`Text` 的字体缩放和布局回流 | 按角色定义 CSS 变量并跟随系统外观。检查缩放和系统字体回退 |
| 图标与系统文字 | 按平台使用 SF Symbols 与系统字体 | 用可用图标集或原生符号桥接，核对重量、语义和授权 | 网页区域使用有授权的图标与系统字体栈，图标按钮给出可访问名称 |
| 安全区与可用尺寸 | size class、窗口边距、安全区与适用的保留区域 | Flutter `LayoutBuilder`、`SafeArea`。React Native `useWindowDimensions` 和项目的 safe-area 组件 | 用容器尺寸、系统标题栏占用和窗口控制的位置做布局 |
| 读屏与键盘 | 标准控件语义与焦点 API | Flutter `Semantics` 和焦点组件。React Native 查 `accessibilityLabel`、`accessibilityRole`、`accessibilityState` 及实际设备行为 | 原生 HTML 语义和必要的 ARIA，配合平台的快捷键与读屏测试 |
| 菜单栏、Dock 与窗口 | SwiftUI `Commands`、AppKit `NSMenu` 与窗口作用域 | macOS target 查当前原生菜单集成，确认应用级和窗口级命令的归属 | 查 Tauri 的应用菜单、快捷键注册、窗口 API 或 Electron 的 `Menu`、`BrowserWindow`。在不同活动窗口检查看命令落在哪里 |
| 系统 Widget 与 Live Activity | WidgetKit、ActivityKit 和独立 target，按平台能力实现 | 主应用经原生桥接或共享数据把状态交给系统扩展 | Web UI 可提供数据，系统入口通过目标平台的宿主或扩展实现 |
| Liquid Glass 与系统窗口材质 | 先核对系统控件和当前 SDK 的材质 API | 视当前组件采用原生材质或可适配的模糊效果 | 原生窗口材质和网页局部模糊分别配置并验收 |

充当修复建议时，点名当前项目能用的组件和平台差异。例如 macOS 的「设置…」可以由宿主菜单打开现有设置窗口，窗口内的通知设置仍由 Web 组件处理。用 `⌘,`、键盘焦点和重开后的设置值验证。[平台交互](design.md) · [Tauri 示例](case.md) · [Liquid Glass](design-liquid-glass.md) · [上游框架对照](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/cross-platform.md)
