# Web UI 体检指南（React / Vue / HTML+CSS / 响应式）

适用于 Web 应用与 Electron / Tauri 内嵌网页，具备最完整的 DOM 几何与计算样式查询能力，确定性体检精度最高。

---

## 一、平台专属阈值与基线

| 维度 | Web 标准 | 常见误区 |
| --- | --- | --- |
| **视口矩阵** | 桌面宽屏 `1440×900` + 紧凑桌面 `1024×768` + 移动端 `390×844`（+ 横向无溢出检查 `scrollWidth <= clientWidth`）× 浅色 / 深色（`prefers-color-scheme`） | 只在开发机 1440px 看一眼，一缩到 1024px 或手机就出现横向滚动条、表头挤烂 |
| **点击区** | 桌面指针 `≥ 24×24 px`（WCAG 2.2 AA）；触控/移动端 `≥ 44×44 px` | 小图标链接只有 `14×14 px` 且没扩 padding |
| **WCAG 对比度** | 正文 `≥ 4.5:1`，大字（≥18pt 或 ≥14pt 粗体）与 UI 控件边界 `≥ 3.0:1` | 占位符、禁用外文字或毛玻璃上的半透明字对比度掉到 `2.x:1` |
| **滚动与层级** | 严禁非预期横向滚动；`position: fixed / sticky` 浮层不可盖住底部最后一条内容或抢走点击 | `overflow: hidden` 裁掉下拉菜单/阴影，或 `z-index` 冲突导致按钮点不到 |

---

## 二、L1 源码静态规则（Web 必查）

1. **样式与 Token 纪律**
   - 扫描 CSS/JSX/Tailwind 中的硬编码颜色（`#fff` / `rgb(...)`）和魔法像素值，强制收敛到 CSS Variables / Design Tokens；
   - 检查破坏布局性能的动画（禁止对 `width / height / top / left` 做高频过渡引起 Layout Thrash，改用 `transform / opacity`）。
2. **布局与可访问性静态项**
   - 禁止用 `<div onClick>` 替代 `<button>` / `<a>`（缺少键盘焦点、`Enter/Space` 触发和 ARIA 语义）；
   - Flex/Grid 子项包裹滚动容器时，检查是否遗漏 `min-height: 0` / `min-width: 0`（缺失会导致滚动区无限撑开页面、破坏独立滚动）；
   - 玻璃/毛玻璃（`backdrop-filter: blur(...)`）元素禁止同时叠加高不透明度纯色背景（`alpha > 0.8` 会让 blur 失效）。
3. **工具**：Stylelint、ESLint (`eslint-plugin-jsx-a11y`)、`design-lint`、以及项目自定义 AST 规则。

---

## 三、L2 DOM 几何 + 计算样式 + 墨迹体检（Playwright 驱动）

用无头浏览器（Playwright）在真实页面上注入一段只读几何测量脚本，**毫秒级**拿到精确到 `0.1 px` 的布局证据（也可搭配 LayoutLens / axe-core）：

1. **横向溢出检测**：`document.documentElement.scrollWidth > window.innerWidth + 1` 直接报 `web/horizontal-overflow`，并递归找出 `rect.right > viewportWidth` 的肇事节点。
2. **同列边缘对齐与基线对齐**：对同一栏/同一容器内的表单标签、输入控件、列表项标题与右侧元数据调用 `getBoundingClientRect()`，检查左/右边缘方差 `> 4 px` 或同行元素中心/基线错位 `> 3 px`。
3. **文字溢出与意外截断**：检查 `el.scrollWidth > el.clientWidth + 1`（无预期 `text-overflow: ellipsis`）或 `el.scrollHeight > el.clientHeight + 2`（多行文本被固定高度静默裁切）。
4. **真实命中与遮挡检测（比纯矩形相交更准）**：
   - 对每个可见可交互元素中心点执行 `document.elementFromPoint(cx, cy)`；如果命中的既不是该元素也不是其后代，说明被透明遮罩、sticky 顶栏或浮动底栏挡住了，直接报 `web/control-occluded`！
5. **计算对比度与毛玻璃验证**：结合 `getComputedStyle(el)` 与截图采样计算真实前景/背景对比度（覆盖渐变和图片背景），确认深色模式下无残留亮白区块。
6. **组件级视觉回归**：不要整页无差别像素 diff；对关键组件用 `locator.screenshot()` 截屏，配 L2 数值交给 L3 复核。

---

## 四、L4 交互与状态属性断言（Web 关键路径）

用 Playwright + ARIA Accessibility Snapshot（`page.accessibility.snapshot()`）做基于属性的断言：
1. **弹窗/抽屉不变量**：打开任意 `role="dialog"` 后，焦点自动移入弹窗、关闭按钮可见且 `elementFromPoint` 命中自身、按 `Escape` 可关闭且焦点回到触发元素。
2. **表单与键盘不变量**：Tab 键能按视觉顺序走完所有控件且有可见 `:focus-visible` 轮廓；提交报错后，错误信息出现在对应字段附近并关联 `aria-describedby` / `role="alert"`。
3. **IME 组字保护**：输入框监听 `compositionstart / compositionend`（或 `e.isComposing`），中文输入法选词回车绝不误提交表单。
4. **独立滚动与浮动底栏**：长列表滚到底部时，最后一条内容的 `bottom` 必须高于底部浮动输入栏的 `top`（不被遮挡）。
