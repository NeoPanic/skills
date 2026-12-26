# iOS / iPadOS UI 体检指南（SwiftUI / UIKit）

适用于 iPhone 与 iPad 原生应用，重点关注触控人体工学、安全区、Dynamic Type 动态字号、键盘避让与多尺寸适配。

---

## 一、平台专属阈值与基线

| 维度 | iOS / iPadOS 标准 | 常见误区 |
| --- | --- | --- |
| **最小触控区** | **`44×44 pt`**（Apple HIG 触控硬标准） | 仅把图标画成 `20×20` 却没给 `.frame(minWidth: 44, minHeight: 44)` 或 `.contentShape(Rectangle())` |
| **安全区与边缘边距** | 左右标准内容边距 `≥ 16 pt`（紧凑屏）/ `≥ 20 pt`（常规与 iPad）；严禁正文或按钮侵入灵动岛/刘海、底部 Home Indicator | 用硬编码 `padding(.top, 44)` 代替 `safeAreaInset` / `safeAreaLayoutGuide` |
| **测试矩阵** | iPhone SE（375×667 紧凑屏）+ iPhone Pro（393×852 / 402×874）+ iPad Split View（窄分屏 `320–375 pt` 与横屏）× 浅/深色 × **Dynamic Type（Default + Accessibility AX2/AX3）** | 只看默认字号和大屏 Pro，换 SE 或开启大字体后按钮文字换行截断、HStack 挤爆 |
| **WCAG 对比度** | 正文 `≥ 4.5:1`，大字/图标 `≥ 3.0:1`，同时检查「增加对比度（Increase Contrast）」辅助开关 | 浅灰副标题在毛玻璃/卡片底板上对比度掉到 `2.x:1` |

---

## 二、L1 源码静态规则（iOS 必查）

1. **触控与手势**
   - `onTapGesture` 必须配语义控件（优先 `Button`）或补 `.accessibilityAddTraits(.isButton)`；禁止无缘无故重写系统 `swipeActions` / 导航返回手势。
   - 所有纯图标按钮检查是否保证了 `44×44 pt` 可点击热区。
2. **Dynamic Type 与截断**
   - 禁止对正文大面积写死 `.font(.system(size: ...))`（无法随系统字号缩放），应使用 `.body / .callout / .headline` 或 `@ScaledMetric`。
   - 水平排列的标签+按钮组合在 `.accessibilitySize` 下应能切为 `ViewThatFits` 或纵向堆叠，避免文字被压成 `...`。
3. **弹窗与键盘**
   - `sheet` / `fullScreenCover` 必须明确关闭路径（下滑关闭或显式关闭按钮），提交中加 `.interactiveDismissDisabled(submitting)`。
   - 底部输入栏优先走 `.safeAreaInset(edge: .bottom)`，避免手动算键盘高度错位。
4. **深浅色与语义色**：禁止硬编码 `Color.white / .black / UIColor.white`，统一用 `.systemBackground` / `.secondarySystemBackground` / Asset Color Set。

---

## 三、L2 几何 + 墨迹 + 动态字号体检

1. **真实容器渲染**：把页面包在真实 `UINavigationController` / `NavigationStack` + `UITabBarController`（如有）+ 模拟安全区（`additionalSafeAreaInsets`）中渲染，避免测出“脱离导航栏才对齐”的假象。
2. **多维度确定性检查**：
   - **触控热区**：遍历可见 `UIControl` / `UIAccessibilityElement`，宽或高 `< 44 pt` 报 `ios/touch-target-too-small`；相邻可点元素边界间距 `< 8 pt` 报 `ios/touch-target-crowding`；
   - **安全区侵入**：任何非纯背景装饰元素的视觉墨迹进入顶部状态栏/灵动岛区或底部 Home Indicator `34 pt` 区，报 `ios/safe-area-intrusion`；
   - **文字截断检测**：对比文本控件的 `intrinsicContentSize` / `sizeThatFits` 与实际渲染 `bounds`，或在大字号（AX2）下检查文本高度是否被父容器裁剪；
   - **列表/卡片边缘对齐**：扫描每行左/右视觉墨迹边界，确保与导航栏标题或卡片边距在同一基准线上（差值 `≤ 4 pt`）。
3. **外置驱动方式**：
   - 若项目允许 XCTest，原生 `app.performAccessibilityAudit()` 可零依赖直接覆盖对比度、点击区、描述缺失、动态字号截断；
   - 若仓库禁止留存测试 target，可通过本机临时脚本 + `simctl` / 临时宿主工程或外部设备驱动（如 `agent-device`）在模拟器上采集截图与无障碍树，跑完清理临时目录。

---

## 四、L4 交互不变量（iOS 关键路径）

1. **键盘弹起不遮挡**：输入框聚焦弹出软键盘后，输入框本身、报错提示与主提交按钮必须全部位于键盘顶部之上且可见。
2. **弹窗可退出与防重**：下滑关闭 / 点击取消不触发提交；提交中连续点击确认按钮只产生一次请求。
3. **长列表与滚动位置**：进入详情再返回列表、或流式追加内容期间用户向上翻阅时，页面不得把用户强行拖回底部。
4. **旋转与分屏**：iPad 窄分屏与横竖屏切换后，无控件越界、无弹窗被裁断。
