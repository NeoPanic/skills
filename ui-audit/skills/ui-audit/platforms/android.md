# Android UI 体检指南（Jetpack Compose / XML View / Material 3）

适用于 Android 手机、平板与折叠屏应用，核心关注 Material 3 触控区、Edge-to-Edge 系统栏避让、字体缩放与 Compose 语义树。

---

## 一、平台专属阈值与基线

| 维度 | Android / Material 3 标准 | 常见误区 |
| --- | --- | --- |
| **最小触控区** | **`48×48 dp`**（Material 3 与 Google Play 无障碍扫描硬标准） | Compose 里给 `IconButton` 强行改 `Modifier.size(24.dp)` 导致触控区缩水 |
| **系统栏避让（Edge-to-Edge）** | Android 15+ 强制 Edge-to-Edge：顶部避让 `statusBarsPadding()`，底部避让 `navigationBarsPadding()` + `imePadding()` | 底部按钮或输入框与手势导航条（Gesture Pill）或三键导航栏重叠 |
| **测试矩阵** | 紧凑手机（360×800 dp）+ 常规手机（412×915 dp）+ 折叠屏/平板（600–840 dp）× 浅色 / 深色 × **Font Scale `1.0x` 与 `1.5x–2.0x`** | 固定高度 `height(48.dp)` 框死带文字的按钮/卡片，字体放大到 1.5x 直接上下裁切 |
| **WCAG 对比度** | 正文 `≥ 4.5:1`，大字/图标 `≥ 3.0:1`（对齐 Accessibility Scanner） | 深色主题 `surface` 与 `surfaceContainer` 阶差不足，卡片融成一片 |

---

## 二、L1 源码静态规则（Android 必查）

1. **触控与点击**：
   - `Modifier.clickable` 未提供最小 `48.dp` 触控区或缺少 `Role` / `contentDescription`；
   - 嵌套可滚动容器未声明固定高度或错误嵌套导致运行时崩溃/滚动卡死。
2. **硬编码与缩放陷阱**：
   - 禁止裸写 `Color(0xFF...)` 替代 `MaterialTheme.colorScheme.*`；
   - 禁止给含文字容器写死 `Modifier.height(...)`（应使用 `heightIn(min = ...)`），防系统字体放大裁切；
   - 禁止用 `dp` 定义字体大小（必须用 `sp`）。
3. **Edge-to-Edge 与键盘**：
   - 根 `Scaffold` 必须消费 `innerPadding`（不丢弃参数）；底部输入框必须挂 `imePadding()` + `navigationBarsPadding()`。
4. **静态工具**：Android Lint（`ContentDescription`、`TouchTargetSizeCheck`、`HardcodedText`）+ Detekt / Compose Lint Rules。

---

## 三、L2 几何 + 墨迹 + 对比度体检

1. **双渠道采集（无需真机肉眼猜）**：
   - **离线主机渲染（秒级）**：Compose 侧可借助无头渲染工具（Paparazzi / Roborazzi，若仓库禁留测试代码则放在仓库外临时模块执行）在 JVM 直接出多配置 PNG + 语义树边界；
   - **模拟器实时抓取**：通过 `adb shell uiautomator dump` 拉取真实 `bounds="[x1,y1][x2,y2]"` 视图层级，配合 `adb exec-out screencap -p` 同步抓图，跑统一几何+墨迹扫描脚本。
2. **核心确定性断言**：
   - **48dp 触控区**：所有 `clickable="true"` 节点换算为 `dp` 后，宽或高 `< 48 dp` 报 `android/touch-target-small`；
   - **重叠与越界**：同一层级可见 `clickable` 节点交集 `> 4 dp` 报 `control-overlap`；
   - **Edge-to-Edge 侵入**：底栏可点元素进入系统导航栏区域（`bounds.bottom > screenHeight - navBarHeight`）报 `android/nav-bar-overlap`；
   - **文字裁切与字体缩放**：在 `adb shell settings put system font_scale 1.5` 下重抓一次，对比是否出现省略号异常增多、按钮越界或高度溢出；
   - **同列对齐与深浅色对比度**：用位图墨迹扫描核对列表/卡片左右对齐差值 `≤ 4 dp`、深色模式下无亮白顶/底条。

---

## 四、L4 交互不变量（Android 关键路径）

通过 Compose Semantics / `uiautomator` 校验：
1. **返回键不变量**：打开 `ModalBottomSheet` / `Dialog` 后触发系统返回（`KEYCODE_BACK` / 预测性返回手势），弹窗必能干净退出且不误触提交。
2. **配置变更不丢态**：横竖屏切换或暗黑模式切换（`adb shell cmd uimode night yes/no`）后，已输入的表单草稿、选中 Tab 与滚动位置不重置。
3. **IME 避让不变量**：点击输入框弹出软键盘后，输入框和发送按钮的 `bounds.bottom` 必须小于键盘顶部 `y`。
4. **无障碍标签完整**：所有 `clickable=true` 且无子文本的图标按钮必须有非空 `content-desc`。
