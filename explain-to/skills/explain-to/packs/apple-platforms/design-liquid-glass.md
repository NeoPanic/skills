# Liquid Glass

先确认系统版本、构建 SDK、标准组件和实际渲染来源。系统工具栏、标签栏、侧栏和弹出表面会随平台和组件采用当前材质。自定义效果时区分承载操作的功能层与文本、列表、卡片等内容层。内容层需要层次时用语义合适的标准材质，滑块或开关等瞬时交互按系统控件判断。[Materials](https://developer.apple.com/design/human-interface-guidelines/materials) · [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)

## 看实际效果

| 检查项 | 观察什么 |
| --- | --- |
| 层次与用量 | 核对自定义玻璃是否集中于浮动导航和关键控件。多层叠加时检查内容、前景操作和触摸区域是否还能看清。 |
| 常规与清透变体 | 多文字表面或复杂背景先试常规变体。清透变体用于能支撑对比度的富媒体，亮色媒体可从 Apple 建议的 35% 遮暗层试起，再根据系统播放控件已有的遮暗及实测效果调整。 |
| 色彩和可读性 | 先看默认单色标签在滚动经过不同明度或高饱和内容时的对比。着色集中于主操作、选中或重要状态，主按钮可优先给背景着色。检查初始滚动位置和滚动后的结果。 |
| 滚动边缘 | 确认内容经过工具栏或侧栏时的边缘过渡，核对不透明自定义栏背景是否覆盖了系统效果。富媒体是否延伸到合适的区域，以实际布局验收。 |
| 辅助设置 | 在减弱动态效果、减少透明度、增强对比度和系统支持的玻璃外观下实测。自绘材质按状态提供更实的背景、清晰边缘或静态过渡。检查命中区域与标签可读性。 |
| 标准材质 | 用系统材质的语义、厚度和前景颜色匹配内容层，文字和细节优先保证对比。iOS 和 iPadOS 核对材质厚度及标签的 vibrancy 层级，macOS 根据用途选择窗口内或窗口后混合。 |

[Color](https://developer.apple.com/design/human-interface-guidelines/color) · [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) · [Branding](https://developer.apple.com/design/human-interface-guidelines/branding) · [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars) · [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)

## 按框架实施

| 框架 | 实现与验收 |
| --- | --- |
| SwiftUI、UIKit、AppKit | 确需自定义时，SwiftUI 查 `glassEffect(_:in:)`、`GlassEffectContainer` 和按钮样式。UIKit 查 `UIGlassEffect`、`UIGlassContainerEffect`、`UIButton.Configuration`。AppKit 查 `NSGlassEffectView`、`NSGlassEffectContainerView`。容器需按平台能力测试临近控件的合成和状态变化。 |
| Flutter | 先核对 Cupertino 组件现有外观。自绘时把 `BackdropFilter` 裁剪到功能层区域，配合半透明填充及前景色。读取当前可用的对比度、动态效果和平台设置，必要时通过宿主传递减少透明度的状态。 |
| React Native | 核对 `expo-blur`、其他 blur 组件或当前原生组件的系统版本和平台支持。iOS 查看 `AccessibilityInfo` 暴露的状态与变化事件。在 Android 根据可用实现、系统设计和实测成本选择呈现。 |
| Tauri、Electron | 区分系统窗口材质和 WebView 内的 `backdrop-filter`。检查宿主的 vibrancy 或窗口材质选项。网页层用实际引擎探测 CSS 外观与辅助设置支持，必要时由宿主提供系统状态。动画背景下验证旧设备和窄窗口的滚动表现。 |

项目自定的模糊半径、透明度和饱和度应通过可读性及性能验证。官方规范以 Apple 页面列出的适用条件为准。[源码检查](design-code-audit.md) · [上游 Liquid Glass 手册](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/hig/liquid-glass.md)
