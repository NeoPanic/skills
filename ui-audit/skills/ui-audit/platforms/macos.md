# macOS UI 体检指南（SwiftUI / AppKit / Liquid Glass）

适用于 macOS 原生客户端（SwiftUI、AppKit、混编 Web/OpenUI 组件）。

---

## 一、平台专属阈值与基线

| 维度 | macOS 标准 | 常见误区 |
| --- | --- | --- |
| **最小点击区** | 指针标准：工具栏/行内图标按钮 `≥ 22×22 pt`（硬下限 `16 pt`），主按钮高 `≥ 28 pt`；豁免原生 `NSSwitch`（28×16 pt） | 误套 iOS 触控 `44×44 pt` 会导致全屏假报 |
| **分割线呼吸间距** | 工具栏项/标题距 `NSSplitView` 分割线 `≥ 10–12 pt`；侧栏行/时间戳距分割线或滚动条 `≥ 8–10 pt` | `.toolbar` `.navigation` 返回按钮在 `.unified` 下极易紧贴分割线（仅 `0.5 pt`） |
| **视口矩阵** | 常规窗 `1120×760` + 窄窗 `620×480`（设置窗 `780×580` / `620×440`）× `aqua`（浅色）/ `darkAqua`（深色） | 只测大屏容易漏窄窗工具栏挤压、单列切换和底部溢出 |
| **WCAG 对比度** | 正文 `≥ 4.5:1`，图标/次级标签 `≥ 3.0:1`，深色模式页头/页脚带亮度 `< 0.60` | 模态 `.sheet` 漏写窗口背景在深色下页头页脚直接闪白 |

---

## 二、L1 源码静态规则（macOS 必查）

1. **废弃与平台惯例**
   - 禁止 `NavigationView`（改用 `NavigationSplitView` / `NavigationStack`）；优先 `.foregroundStyle` 而非 `.foregroundColor`。
   - 禁止裸写 `Color.white / Color.black / Color.gray` 或裸 RGB，必须走系统语义色或设计系统 Token。
2. **Liquid Glass（macOS 26+）防退化**
   - **禁止实色糊死玻璃**：`.glassEffect(...)` / `.glassSurface` 前严禁垫不透明度 `> 0.35` 的实色 `.background(...)`，否则玻璃折射直接失效。
   - **谨慎玻璃叠玻璃**：在 `.glassSurface` 内嵌次级操作按钮时，核对深浅色文字对比度，避免发灰。
   - **滚动边缘顺序**：`.safeAreaBar(edge: .bottom)` / `.chatBar` 必须紧贴滚动容器、位于外层 `.background(...)` 之前，才能触发原生滚动边缘折射。
3. **AppKit / SwiftUI 混编高发坑**
   - 自定义底色的 `TextEditor` 必须加 `.scrollContentBackground(.hidden)`，否则 AppKit 原生文本框白/黑底会盖住圆角容器。
   - 带 `@Environment(\.dismiss)` 的 `.sheet` 顶层显式设置 `.background(Color(nsColor: .windowBackgroundColor))`（或语义背景），防深色页头/页脚闪白。
   - 分组 `Form` 的多行中文 `footer` 显式加 `.multilineTextAlignment(.leading)` 与 `.frame(maxWidth: .infinity, alignment: .leading)`，防 macOS grouped Form 末行右偏。
   - 列表行内次级 `Button` 禁止 `.frame(maxWidth: .infinity)`，按钮须按自身内容收缩。
   - 顶栏与空间利用率：分段切换（`.segmented`）与页面级 `+`/刷新操作优先放入 `.toolbar`（`.principal` / `.primaryAction`），不要在 `Form` 或页面顶部再多占一整行。
4. **外置 CLI 可选补充**：`npx hig-doctor .` 可作为只读源码扫描参考，重点看 `swift/` 规则下的严重项。

---

## 三、L2 真实宿主离屏几何 + 墨迹体检（锁屏也能跑）

**最关键技巧：区分两套离屏宿主，缺一不可。**

1. **Suite A：真实 `NSWindow(.unified)` 离屏宿主（查窗口壳层、工具栏、分割线、侧栏）**
   - 用 `NSWindow(styleMask: [.titled, .closable, .resizable, .fullSizeContentView])` + `window.toolbarStyle = .unified` + `NSHostingController` 挂真实主窗口与设置窗口，`window.orderBack(nil)`（后台不抢焦点，且锁屏仍可离屏 `cacheDisplay` 截图）。
   - 同时采集 **AppKit `NSView` 树** + **`NSAccessibilityProtocol` 虚拟子节点** + **`NSBitmapImageRep` 渲染墨迹边界**：
     - 定位 `ListCoreScrollView / NSSplitView` 分割线坐标 `splitX` 与 `NSScroller`（典型宽 `15 pt`）占位；
     - 对比侧栏 `SearchField`、选中行 `ListTableRowView`、内容 `ListTableCellView` 以及右侧时间戳的实际墨迹 `inkMaxX`，抓出 `rightInset` 不对齐与贴边；
     - 检查顶栏 `y < 60` 的按钮/标题距 `splitX` 的净距离（`< 10 pt` 报 `toolbar-divider-crowding`）。
   - **防崩溃注意**：离屏测试进程退出前不要对带 SwiftUI `NSHostingController` 的 `NSWindow` 强行 `window.close()`，避免 SwiftUI 析构时偶发 EXC_BAD_ACCESS。
2. **Suite B：Headless `NSHostingView` 宿主（查独立弹窗、多栏卡片、宽/窄窗矩阵）**
   - 快速跑 `aqua` / `darkAqua` × 宽/窄尺寸，检查：
     - 祖先 `NSClipView.visibleRect` 过滤后的可见控件越界与两两重叠（按钮外发光/圆角边框重叠也能抓到）；
     - 顶带/底带平均亮度（深色模式 `> 0.60` 判闪白）；
     - 弹窗页头与底栏左右边距对称性。

> 若目标仓库禁止保留测试代码，把 L1/L2 放进仓库外目录（如 `~/.local/share/<app>-ui-audit/`），构建临时 Swift 包时拷贝 `Package.resolved` 并加 `--disable-automatic-resolution` 避免每次联网拉包卡顿，跑完清理 `/tmp` 产物。

---

## 四、L4 原生 AX 树交互不变量（需解锁桌面 + 辅助功能权限）

用 Swift 调用 `ApplicationServices` 的 `AXUIElementCreateApplication(pid)` 直连运行中的 `.app`（无需在仓库引入 `XCUITest` target）：

- 先检查 `AXIsProcessTrusted()` 和 `kAXWindowsAttribute`（锁屏时 `AXUIElement` 可能只返回空壳，此时自动跳过 L4 并明确标注未验收，不报假错）。
- 关键断言：
  1. 任意 `AXSheet` 打开时，关闭/取消 `AXButton` 存在、`AXEnabled == true` 且在窗口边界内；
  2. `⌘,` 打开设置窗口、`⌘N` 后 `AXFocusedUIElement` 为主输入框；
  3. 列表切换 `A → B → A` 后草稿 `AXValue` 保留；
  4. 中文输入法组字确认回车不触发发送，仅预期发送快捷键生效；
  5. 多面板界面下每个面板拥有独立 `AXIdentifier` 的输入控件，草稿互不串台。
