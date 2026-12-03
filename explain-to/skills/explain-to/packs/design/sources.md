# 公开设计 skills 与参考规范

下列做法已转成包内的中文规则。按当前问题选择方法，项目的设计规范与真实界面提供具体取值和验收条件。

| 来源 | 适用问题与纳入的做法 |
| --- | --- |
| [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | 新界面从产品、受众和实际内容找视觉方向。排版、分隔和动效各有信息职责。 |
| [Impeccable](https://github.com/pbakaus/impeccable/blob/main/.agents/skills/impeccable/SKILL.md) | 先找现有视觉依据，按改动范围区分局部润色与整体改版。评审时把视觉判断落到可观察的证据。 |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md) | 按产品类型检索候选设计模式。维护项目共享 token，页面确有例外时再记录覆盖范围。 |
| [oil-ui](https://github.com/oil-oil/oil-ui/blob/main/SKILL.md) | 用同内容对比不同设计方向。走主任务路径，并查看真实画面。 |
| [Google Stitch Enhance Prompt](https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-utilities/skills/enhance-prompt/SKILL.md) | 把口头需求拆成视觉意图、页面结构和组件描述，结合已有 `DESIGN.md` 限定修改范围。 |
| [Figma Design to Code](https://github.com/figma/mcp-server-guide/blob/main/skills-figquery/figma-design-to-code/SKILL.md) | 同看选中的稿件与项目现有组件、资源和 token，再用目标状态的画面核对实现。 |
| [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) | 核对 Web 键盘焦点、表单、动效、窄屏和本地化。源码发现可定位到具体组件。[核对项原文](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md) |
| [Anthropic Canvas Design](https://github.com/anthropics/skills/blob/main/skills/canvas-design/SKILL.md) | 海报、封面等静态作品用构图、尺度和空间建立视线顺序，把文字留给必须传达的信息。 |
| [花叔 Design](https://github.com/alchaincyf/huashu-design/blob/master/SKILL.md) | 以受众的观看距离、每屏承担的任务和交付媒介决定内容容量，原型、演示与商店图分开考虑。 |

项目需要机器可读设计规范时，查 token 的结构、引用和校验规则。[Google DESIGN.md 规范](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md)

无障碍合规检查以适用的标准条款为准。[WCAG 2.2](https://www.w3.org/TR/WCAG22/)
