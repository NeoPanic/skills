# Swift 并发、状态与数据

遇到涉及数据的需求，先找出数据主本、写入入口和状态拥有者。把「我已经改了」「这台已经存了」「另一台已经看到」分别落到可观察的状态，供界面反馈和验收使用。

## SwiftUI 状态与并发

- 先判断状态属于单个 view、窗口、账户还是共享持久层。搜索文本、选中项和窗口恢复通常有各自的作用范围。采用 Observation 前核对最低系统版本，已有 `ObservableObject` 的项目可以按功能渐进迁移。[Migrating to the Observable macro](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro)
- 把「搜快了显示旧结果」「返回页面还在加载」翻成任务寿命和结果顺序。视图关联任务可用 `.task(id:)` 管理取消时机，异步工作需配合取消，提交结果前检查当前请求仍有效。UI 所属状态放在合适的 `MainActor` 边界，重计算和同步 I/O 按工作性质隔离。
- Swift 6 迁移以现有模块的 Swift language mode 与隔离设置为起点，逐步核对 `Sendable`、actor 隔离和跨 actor 参数。为回调建立明确的并发边界，使用 `@unchecked Sendable` 前要能说明类型的同步保证。[The Swift Programming Language · Concurrency](https://docs.swift.org/latest/documentation/the-swift-programming-language/concurrency/) · [Swift 6 Concurrency Migration Guide](https://www.swift.org/migration/documentation/migrationguide/)

## 本地存储与跨设备同步

- 按数据特性选择机制。偏好设置可用 `UserDefaults`，凭据用 Keychain，用户文件走文件或文档存储，结构化数据沿用项目的持久层。评估用 SwiftData 替换 Core Data 时，核对系统覆盖范围、旧数据、约束和同步需求。[Core Data](https://developer.apple.com/documentation/coredata) · [SwiftData](https://developer.apple.com/documentation/swiftdata) · [SwiftData 与 widgets 示例](https://developer.apple.com/documentation/swiftui/backyard-birds-sample) · [Keychain Services](https://developer.apple.com/documentation/security/keychain-services)
- 变更结构时，用已发布版本生成的存储或可复现的脱敏副本走升级路径。验证已有数据、关系、空值和迁移失败后的行为，说明撤回版本时旧客户端能否继续读写。[SchemaMigrationPlan](https://developer.apple.com/documentation/swiftdata/schemamigrationplan)
- 「iCloud 同步」先确认是同一账号的私有数据、多人共享还是已有服务端的数据。写清离线期间能否编辑、冲突如何处理、删除如何传播、换账号后显示什么。若采用 CloudKit，核对容器、账号以及开发和生产环境，并用两个设备和指定账号走新增、离线修改、恢复网络与冲突。[CloudKit](https://developer.apple.com/documentation/cloudkit)
