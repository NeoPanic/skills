# 生命周期与系统集成

用户说「后台」时先确认触发动作、期望完成的时间、结果出现的位置，以及 App 退到后台、系统挂起、用户强制退出、重启设备分别要覆盖哪些状态。支持条件随平台、系统版本和能力变化。

## 应用、窗口与后台任务

- 把进程、窗口或 scene 的状态与业务任务状态关联起来。草稿、窗口 selection 和下载进度分别确认作用范围和恢复时点。测试返回应用、关闭再开窗口和重启进程时要恢复哪些数据。[SwiftUI App](https://developer.apple.com/documentation/swiftui/app) · [Restoring your app’s state with SwiftUI](https://developer.apple.com/documentation/swiftui/restoring-your-app-s-state-with-swiftui)
- 「锁屏继续上传」「每天早上同步一次」需要不同方案。前者可评估后台 `URLSession`，后者要把期望刷新时间与系统实际调度分开，按工作类型选择 Background Tasks 或后台推送。写清任务过期、网络断开和下次打开 App 时如何续传、重试或显示上次更新时间。[Choosing Background Strategies for Your App](https://developer.apple.com/documentation/backgroundtasks/choosing-background-strategies-for-your-app) · [URLSession](https://developer.apple.com/documentation/foundation/urlsession)
- macOS 的菜单栏入口、Dock 显示和登录时启动各有配置。`MenuBarExtra` 提供入口，`LSUIElement` 影响应用的 Dock 表现，支持的系统可用 `SMAppService` 管理登录项或随包 helper。验收登录项状态、退出路径，以及窗口关闭后哪些工作还在进行。[MenuBarExtra](https://developer.apple.com/documentation/swiftui/menubarextra) · [LSUIElement](https://developer.apple.com/documentation/bundleresources/information-property-list/lsuielement) · [SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice)

## 从系统入口完成任务

| 功能 | 需求与验收要点 | 参考 |
| --- | --- | --- |
| Widget、表盘复杂功能与 Live Activity | WidgetKit 受 timeline 和 reload budget 约束，写清更新延迟与无数据占位。跟踪进行中的事件时，按目标平台评估 ActivityKit，验证更新、结束和失效后的展示。 | [Keeping a widget up to date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date) · [ActivityKit](https://developer.apple.com/documentation/activitykit) |
| 快捷指令、系统搜索与操作 | 为 App Intents 写清用户能调用的动作、实体和参数，测试输入缺失、记录已删和需要登录时的结果。 | [App Intents](https://developer.apple.com/documentation/appintents) |
| Watch 与 iPhone | 先确认独立运行还是配套使用，明确数据主本。Watch Connectivity 的即时通信取决于对端可达性，检查手机离线时的数据与操作，以及恢复连接后的补传。 | [Transferring data with Watch Connectivity](https://developer.apple.com/documentation/watchconnectivity/transferring-data-with-watch-connectivity) |
| HealthKit | 指明读写的数据类型和用途，核对目标设备与授权能力。按授权不足或查询为空设计界面，空读数无法用于判断用户拒绝了读取。 | [Authorizing access to health data](https://developer.apple.com/documentation/healthkit/authorizing-access-to-health-data) |
| Universal Links | 同时核对 app 的 Associated Domains 和网站的 `apple-app-site-association`。用实际域名验证 App 已安装与未安装的落点，再走一次需要登录或记录不存在的链接。 | [Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains) |
| 推送与本地通知 | 核对请求权限的时机、收到通知后的跳转、关闭通知后的应用内入口。远程推送按所用安装渠道检查 APNs 环境，并用真机覆盖实际投递链路。 | [User Notifications](https://developer.apple.com/documentation/usernotifications) · [Asking permission to use notifications](https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications) |
