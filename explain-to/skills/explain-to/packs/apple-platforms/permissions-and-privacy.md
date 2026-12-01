# 权限、沙盒与隐私

「给权限」从一次业务动作开始，写清访问哪个资源、为什么访问、授权出现在哪一步、用户拒绝或后来撤销时还能做什么。应用、extension 和 helper 可能各用不同签名与权限，按实际执行动作的 target 检查。

| 层级 | 应核对的证据 | 来源 |
| --- | --- | --- |
| Capability 与 entitlement | Xcode target 的能力、签名产物实际携带的 entitlement，以及需要时 provisioning profile 允许的范围。对 App Groups 核对参与进程的 group ID 与实际访问的共享容器。 | [Adding capabilities](https://developer.apple.com/documentation/xcode/adding-capabilities-to-your-app) · [Entitlements](https://developer.apple.com/documentation/bundleresources/entitlements) · [Configuring app groups](https://developer.apple.com/documentation/xcode/configuring-app-groups) |
| 用户授权与用途说明 | 按 API 查 `Info.plist` 的 usage description 和授权状态。用新安装或可复现的权限状态覆盖允许、拒绝、受限与撤销，确认设置入口及降级行为。macOS 涉及录屏、输入监控等资源时，在实际签名产物中检查系统隐私授权。 | [Protecting the user’s privacy](https://developer.apple.com/documentation/uikit/protecting-the-user-s-privacy) · [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) |
| macOS App Sandbox | 先检查文件是否在容器内。用户主动选择外部文件或文件夹时，按用途检查读写 entitlement 和系统文件选择流程。跨启动使用时验证 security-scoped bookmark 的保存、解析、访问时段和失效后的重新授权。 | [App Sandbox](https://developer.apple.com/documentation/security/app-sandbox) · [Accessing files from the macOS App Sandbox](https://developer.apple.com/documentation/security/accessing-files-from-the-macos-app-sandbox) |
| 隐私清单与 SDK | 回查归档成品中的 `PrivacyInfo.xcprivacy` 与所带 SDK。按用途申报 required reason API，按 Apple 当前名单核对适用的 SDK 隐私清单和签名要求。 | [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files) · [Required reason API](https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api) · [Third-party SDK requirements](https://developer.apple.com/support/third-party-SDK-requirements/) |
| App Store 隐私申报 | 根据 App 和第三方实际的数据收集、关联和用途填写 App Store Connect。将对用户的说明、清单和商店展示与实际行为对照。 | [App privacy details](https://developer.apple.com/app-store/app-privacy-details/) |

解释某个权限问题时，给读者能执行的一步。比如「导出时选过共享目录。应用重启后如果原授权失效，会请你重新选择目录，之前导出的文件仍可从 Finder 打开。」只有验证过这些行为后才把它们写成现状。
