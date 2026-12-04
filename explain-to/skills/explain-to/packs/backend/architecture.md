# 平台选型与架构边界

## 机制要解决的约束

- **控制平面与数据平面（control plane / data plane）**　控制平面负责配置、资源生命周期和策略分发，数据平面处理实际请求或数据流。写清配置版本、传播延迟、允许继续使用旧配置的范围，以及控制平面不可用时读写、撤权和新建资源的行为。用发布成功、配置生效和用户请求分别验收。[AWS · Control planes and data planes](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/control-planes-and-data-planes.html)
- **功能开关（feature flag）**　区分发布控制、实验分组和紧急关闭。约定生效对象、默认值、读不到配置时的行为、回退生效时间、变更审计和清理时机。用户权限在服务端授权边界判断，功能开关可以作为其中一项业务条件。[OpenFeature](https://openfeature.dev/docs/reference/intro/)
- **上下文层（context layer）**　先确认上下文是哪种数据。请求上下文常包含身份、租户、追踪标识和截止时间。服务依赖可由框架的依赖注入管理。AI 检索上下文则涉及资料来源、授权范围、版本与新鲜度。对相关的一种写清来源、寿命、跨进程传播和缺失时的行为。
- **可组合原语（composable primitives）**　把不同入口确实复用的行为拆成契约清晰的单元，例如带租户范围的写入、可查询执行结果的命令和可恢复的任务。组合后重新核对事务、取消、授权与可观测性，单个单元的保证要能传递到整体的业务结果。
- **预先复数化（preemptive pluralization）**　遇到这个说法先核对用户想扩展的维度。若指未来支持多个租户、区域或提供商，当前可厘清作用域和标识的归属。接口改成列表、维护多套实现或引入分片时，需要已有用例或可验证的迁移需求。

## 产品和框架

| 截图里的名称 | 进入工程需求前要确认的内容 |
| --- | --- |
| **Effect / effect-ts** | TypeScript 项目是否需要统一描述错误、依赖、并发、取消或资源生命周期。按现有版本和边界挑一个调用链，核对错误传播、取消后资源释放以及与现有 Promise/框架的互操作。[Effect](https://effect.website/docs/) |
| **Cloudflare / Durable Objects** | Cloudflare 指平台，需确认实际使用的产品。Durable Objects 适合按对象标识协调带状态的工作。若选用它，明确对象键、持久化范围、热点、存储或部署迁移，以及跨对象协调的责任。[Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/) |
| **截图原文 `gemini neon`** | 先核对是否分别指 Gemini 模型服务和 Neon PostgreSQL。若分别涉及两个产品，Gemini 侧核对模型版本、配额、时限和数据处理范围，Neon 侧核对连接、分支或恢复能力及实际延迟。只把已确认的依赖写入方案。[Gemini API](https://ai.google.dev/gemini-api/docs) · [Neon](https://github.com/neondatabase/neon) |

## 与交互体验相连的词

**感知延迟（perceived latency）** 与 **乐观 UI（optimistic UI）** 要和服务端成功边界对齐。前端可先显示「待同步」或临时结果，后端需提供确认、冲突或失败结果，让用户知道何时真正保存。**渐进披露（progressive disclosure）** 和 **信息气味（information scent）** 可用于解释错误与任务状态的界面文案。**土狼时间（coyote time）**、**命中停顿（hitstop）** 和 **冲击帧（impact frame）** 属于游戏交互设计，遇到相关需求时按具体交互语境理解。[前端包](../frontend/PACK.md)
