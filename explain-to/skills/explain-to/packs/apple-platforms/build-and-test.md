# Xcode 构建、测试与性能

## 复现构建

- 从仓库的 README、CI 或已有命令确认是 `.xcworkspace`、`.xcodeproj`、XcodeGen/Tuist 生成工程还是 Swift Package。保留现有生成入口，优先复用已共享的 scheme。在有多个 Xcode 时，先取 `xcode-select -p`、`xcodebuild -version` 和 CI 配置，必要时用 `DEVELOPER_DIR` 为单条命令指定版本。[Xcode system requirements](https://developer.apple.com/xcode/system-requirements)
- 用 `xcodebuild -list` 看 scheme，`-showdestinations` 看实际 destination，`-showBuildSettings` 核对指定配置生效的 deployment target、SDK 和 bundle ID。把 Xcode 版本、Swift language mode、编译 SDK 和最低运行系统分别记下来。Swift Package 的 `swift test` 可覆盖包内逻辑，App target、extension、签名和资源加载用对应 Xcode scheme 验证。[Build settings reference](https://developer.apple.com/documentation/xcode/build-settings-reference) · [Swift Package Manager](https://www.swift.org/documentation/package-manager/)
- 用项目实际值替换下面的工程位置、scheme 和目标设备。需要复查失败或性能时可在别处保存 `.xcresult`，用 Xcode 查看失败用例、日志和附带诊断。[Testing](https://developer.apple.com/documentation/xcode/testing)

```sh
xcodebuild -list -workspace Example.xcworkspace
xcodebuild -workspace Example.xcworkspace -scheme Example -showdestinations
xcodebuild -workspace Example.xcworkspace -scheme Example \
  -destination 'platform=iOS Simulator,id=SIMULATOR_UUID' \
  -resultBundlePath /tmp/Example-run-01.xcresult test
```

## 选择验收环境

| 要证明的结果 | 验收环境与证据 |
| --- | --- |
| 业务规则、状态转换、取消和数据迁移 | 用现有 Swift Testing 或 XCTest 运行用例。触及存储时用代表性旧数据或固定样本。 |
| 正常导航、布局、键盘焦点和回归流程 | 用原生 macOS 或对应模拟器走实际用户路径。XCTest/XCUIAutomation 可覆盖重复的操作，按变更加最低支持系统或代表性窗口尺寸。 |
| 硬件、系统服务、跨设备协作 | 用对应真机覆盖涉及的摄像头、传感器、蓝牙、真实 APNs 投递、Watch 配对或空间交互。报告实际可用设备与覆盖范围。 |
| 安装、升级或外部分发 | 用该渠道产生的包在干净环境验证首次安装，再从已发布版本或可复现的旧版本验证升级及数据保留。 |

[Swift Testing](https://developer.apple.com/documentation/testing) · [XCUIAutomation](https://developer.apple.com/documentation/xcuiautomation) · [Running your app on simulated or physical devices](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)

## 性能与诊断

- 把「慢」「卡」换成一次可复现的场景，如冷启动到首屏、长列表滚动、搜索响应或后台耗电。记录设备、系统、构建配置和数据量，优化前后用同一条件取样。先用 Instruments 定位主线程、视图更新、I/O 或内存，按项目可用的系统和工具链再决定如何度量。[Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance) · [Diagnosing performance issues early](https://developer.apple.com/documentation/xcode/diagnosing-performance-issues-early)
- 遇到线上崩溃时对照发生的 build 和匹配的 dSYM。结合 Xcode Organizer 或已有诊断数据找影响最大的路径，按平台和系统评估 MetricKit 的生产度量与诊断能力。[Diagnosing and resolving bugs in your running app](https://developer.apple.com/documentation/xcode/diagnosing-and-resolving-bugs-in-your-running-app) · [MetricKit](https://developer.apple.com/documentation/metrickit)
