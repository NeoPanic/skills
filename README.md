# explain-to · 说人话

**Explain to AI** — 结合项目和对话，把口头需求转成 AI 能执行的指令。明确要改什么、保留什么，以及怎么验收。

**Explain to Human** — 把专业回答讲成读者能看懂、用得上的内容，按任务选用 Markdown 文字、表格、数据图表、Mermaid 或 HTML。需要筛选、交互探索、并排预览或独立版式时，可选 HTML。

## 安装

### Codex 插件

这条命令会安装 `explain-to` 技能并注册 hook。

```sh
codex plugin marketplace add NeoPanic/skills && codex plugin add explain-to@neopanic
```

安装后打开新的 Codex 会话，在 `/hooks` 中确认信任 `explain-to` 的 `UserPromptSubmit`。此后每次提交都会带入理解需求和组织回答的引导。

卸载插件可运行 `codex plugin remove explain-to@neopanic`。

### Claude Code、Cursor 和其他 Agent

用通用安装器安装技能和内置领域包，之后按需调用。当前随仓库提供的自动引导 hook 由 Codex 插件注册。已经安装 Codex 插件时，给其他 Agent 安装技能可用 `--agent` 指定目标，避免 Codex 菜单出现两个「说人话」。

```sh
npx skills add NeoPanic/skills --skill explain-to
```

用 `--agent` 可以指定一个或多个 Agent，下面的命令会为列出的七个 Agent 安装技能。

```sh
npx skills add NeoPanic/skills --skill explain-to \
  --agent claude-code cursor github-copilot gemini-cli opencode openclaw windsurf -y
```

用 `--agent '*'` 可批量选择安装器支持的 Agent。项目级安装会跳过部分尚无项目配置目录的 Agent，需要装给这些 Agent 时可用 `--agent` 指定名称。需要在用户级安装时，对支持全局技能的 Agent 加 `-g`。[支持的 Agent 和安装路径](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)

```sh
npx skills add NeoPanic/skills --skill explain-to --agent '*' -y
```

## 怎么用

在 Agent 的技能菜单里选 `explain-to` 或「说人话」，也可以在会话中明确要求使用这个技能。

- **给 AI**　「用说人话把刚才的反馈整理成一条 AI 能执行的指令，保留现有 UI。」
- **给人听**　「用说人话把 HTTP 429 讲给客服听，给一句能直接转述的话。」

## 内置领域包

| 任务 | 领域包 |
| --- | --- |
| 把设计感受转成改动要求，查品牌参考或审界面 | [设计](explain-to/skills/explain-to/packs/design/PACK.md) |
| 核对 Apple 平台交互、原生开发与分发 | [Apple 应用开发](explain-to/skills/explain-to/packs/apple-platforms/PACK.md) |
| 定位页面交互、服务端任务或数据查询问题 | [前端](explain-to/skills/explain-to/packs/frontend/PACK.md) · [后端](explain-to/skills/explain-to/packs/backend/PACK.md) · [数据库](explain-to/skills/explain-to/packs/database/PACK.md) |
| 解释数据趋势、流程与状态变化 | [图表](explain-to/skills/explain-to/packs/charts/PACK.md) |
| 理解专业指标和业务说法 | [金融](explain-to/skills/explain-to/packs/finance/PACK.md) · [医疗](explain-to/skills/explain-to/packs/medical/PACK.md) · [制造](explain-to/skills/explain-to/packs/manufacturing/PACK.md) |
| 给人听时，用户明确指定色气风格 | [色气改写](explain-to/skills/explain-to/packs/playful-rewrite/PACK.md) |

团队可以在项目的 `.explain-to/packs/` 下添加自己的表达规则。[自定义领域包](explain-to/skills/explain-to/references/custom-packs.md)

---

# ui-audit · UI 体检

跨端 UI 缺陷定位与验收方法论：按确定性从高到低分四层（L1 源码静态规则 → L2 真实容器几何+墨迹边界+对比度体检 → L3 带证据的语义视觉复核 → L4 无障碍树交互不变量），专抓对齐偏移、控件重叠、空间利用率低、深浅色与材质退化及交互异常。

- **入口**：[ui-audit/skills/ui-audit/SKILL.md](ui-audit/skills/ui-audit/SKILL.md)
- **跨端算法与反模式**：[通用方法与实战技巧](ui-audit/skills/ui-audit/references/methodology.md)
- **分端指南**：[macOS](ui-audit/skills/ui-audit/platforms/macos.md) · [iOS / iPadOS](ui-audit/skills/ui-audit/platforms/ios.md) · [Android](ui-audit/skills/ui-audit/platforms/android.md) · [Web](ui-audit/skills/ui-audit/platforms/web.md) · [Windows](ui-audit/skills/ui-audit/platforms/windows.md)

### 安装 `ui-audit`

Codex 插件：

```sh
codex plugin marketplace add NeoPanic/skills && codex plugin add ui-audit@neopanic
```

Claude Code、Cursor 和其他 Agent：

```sh
npx skills add NeoPanic/skills --skill ui-audit
```
