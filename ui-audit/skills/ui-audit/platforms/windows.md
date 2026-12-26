# Windows UI 体检指南（WinUI 3 / WPF / Fluent Design）

适用于 Windows 桌面原生应用（WinUI 3、WPF、UWP），重点关注多 DPI 缩放（100% / 125% / 150% / 200%）、Fluent 材质（Mica / Acrylic）、键盘焦点与 UI Automation（UIA）树。

---

## 一、平台专属阈值与基线

| 维度 | Windows / Fluent 标准 | 常见误区 |
| --- | --- | --- |
| **DPI 缩放矩阵（核心痛点）** | **`100%` + `125%` + `150%`**（Windows 笔记本默认极常为 125%/150%）× 浅色 / 深色 + **高对比度主题（High Contrast）** | 仅在 100% 测完，切 150% 后非整型像素模糊、固定像素宽度的按钮文字直接裁断 |
| **点击区** | 桌面鼠标/触控混合标准：紧凑图标按钮 `≥ 28×28 DIP`（硬下限 `24 DIP`），Fluent 标准按钮高 `32 DIP`；平板/触控模式 `≥ 40×40 DIP` | 忘记 DPI 换算，把物理像素 `px` 当逻辑单位 `DIP` 算 |
| **窗口壳层与标题栏** | 自定义 TitleBar（`ExtendsContentIntoTitleBar = true`）右侧必须为最小化/最大化/关闭三键留出精确 `RightInset`，拖拽区（`SetDragRectangles`）不可覆盖交互按钮 | 顶栏右侧按钮被系统窗口三键压住，或设置了自定义标题栏导致窗口拖不动 |
| **WCAG 对比度** | 正文 `≥ 4.5:1`，图标/边框 `≥ 3.0:1`；高对比度模式下必须响应系统语义画刷 | 写死纯灰/纯白背景导致 Windows 高对比度主题下文字完全隐身 |

---

## 二、L1 源码静态规则（Windows / XAML 必查）

1. **主题资源与画刷**：
   - 禁止在 XAML 中硬编码 `#FFFFFF / #000000`；必须使用 `{ThemeResource TextFillColorPrimaryBrush}`、`{ThemeResource CardBackgroundFillColorDefaultBrush}` 等 Fluent 语义资源。
2. **Mica / Acrylic 材质防退化**：
   - 窗口启用 Mica / Acrylic 时，根 `Grid` / `NavigationView` 禁止铺不透明纯色 `Background`，否则材质完全不可见；
   - 透明悬浮条与内嵌按钮同样避免材质叠材质导致对比度不足。
3. **布局与缩放防裁切**：
   - 禁止对带文本控件写死固定 `Width` 而不允许扩展（改用 `MinWidth` + 自动换行或 `TextTrimming="CharacterEllipsis"` + `ToolTipService.ToolTip`）；
   - 避免固定像素偏移（`Margin="0,32,0,0"` 硬凑标题栏高度），必须绑定系统标题栏 `Height` / `LeftInset` / `RightInset`。
4. **无障碍标注**：纯图标 `Button` 必须提供 `AutomationProperties.Name` 和 `ToolTipService.ToolTip`。

---

## 三、L2 几何 + 墨迹 + UIA 体检

Windows 原生自带极强的 **UI Automation（UIA）**，无需侵入产品代码即可从外部拿到完整控件坐标与属性：

1. **真实窗口采集**：启动应用主窗口（覆盖常规尺寸 `1200×780`、紧凑尺寸 `720×520`，并分别在 `100%` 与 `150%` DPI 核对），使用 UIA（C# `System.Windows.Automation` / PowerShell / Python `pywinauto` 或 `uiautomation`）提取每个可见节点的 `BoundingRectangle`、`ControlType`、`Name`、`IsEnabled`、`IsOffscreen`，同步截取窗口位图（`PrintWindow` / DXGI）。
2. **核心确定性检查**：
   - **自定义标题栏冲突**：检查所有顶栏交互控件的 `BoundingRectangle` 是否与系统三键区重叠，且与 `NavigationView` 侧栏分割线保持 `≥ 10 DIP` 净间距；
   - **越界与重叠**：过滤 `IsOffscreen == true` 后，检查可见交互控件越界与两两相交（交集 `> 4 DIP` 报 `control-overlap`）；
   - **同列对齐与墨迹扫描**：对渲染位图扫描侧栏/表单/列表的左右实际墨迹边界，检查列内对齐差值 `≤ 4 DIP`、贴边 `≥ 8 DIP`；
   - **深浅色与对比度**：深色主题下检查顶/底条有无遗漏的浅色白条（亮度 `> 0.60`），并用微软 **Accessibility Insights for Windows**（FastPass 自动化扫描）一键校验对比度与 UIA 树合规。

---

## 四、L4 UIA 交互不变量（Windows 关键路径）

用外部 UIA 脚本验证关键状态不变量：
1. **键盘导航与焦点环**：纯 `Tab` / `Shift+Tab` / 方向键可遍历全部交互元素，且焦点可见；`Alt` 快捷键与 `Ctrl+,` / `Ctrl+N` 正常生效。
2. **ContentDialog / Flyout 可关闭**：弹窗打开时主窗口背景控件不可误触发，关闭/取消按钮在 UIA 树中可见可点，按 `Esc` 可退出且焦点正确回归。
3. **DPI 跨屏迁移不糊不乱**：窗口在 100% 与 150% 显示器之间切换（或改缩放比）后，自定义标题栏高度、图标尺寸与分割线对齐不漂移。
4. **中文 IME 保护**：在 `TextBox / RichEditBox` 组字态按回车确认候选词时不误触发默认按钮或发送操作。
