# explain-to · 说人话

**Explain to AI** — 结合当前项目和对话，把口头需求写成可以直接交给 AI 的提示词。

**Explain to Human** — 把 AI 的专业回答讲给具体的读者，按需要用文字、表格或 Mermaid 图表达。

## Codex 一键安装

这条命令会安装 `explain-to` 技能并注册 hook。

```sh
codex plugin marketplace add NeoPanic/skills && codex plugin add explain-to@neopanic
```

安装后打开新的 Codex 会话，在 `/hooks` 中确认信任 `explain-to` 的 `UserPromptSubmit`。之后照常提问，每次提交都会自动带入理解需求和组织回答的引导。两条引导共用一个 hook，在同一轮回答中生效。

卸载插件可运行 `codex plugin remove explain-to@neopanic`。

## 仅安装技能

这条命令适用于只需按需调用技能的场景。

```sh
npx skills add NeoPanic/skills --skill explain-to
```

安装后可以说「用 $explain-to 把我刚才的需求写成提示词」，或者「用 $explain-to 把这段回答讲给客服听」。

内置八个领域包。开发 macOS、iPhone、iPad、Apple Watch、Apple TV 或 Apple Vision Pro 应用时，可以查阅平台设计、工程实践与分发规范。[Apple 应用开发领域包](explain-to/skills/explain-to/packs/apple-platforms/PACK.md)

团队可以在项目的 `.explain-to/packs/` 下添加自己的表达规则。[自定义领域包](explain-to/skills/explain-to/references/custom-packs.md)
