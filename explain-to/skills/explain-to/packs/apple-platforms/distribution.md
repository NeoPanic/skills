# 签名、公证与分发

先把「给别人装」落到目标人群、设备、区域和交付物。开发运行、内测、经审核上线、官网直发各有不同的签名与验收路径。说明失败发生在构建、归档、导出、上传、处理、审核、安装还是首次启动。[Distributing your app for beta testing and releases](https://developer.apple.com/documentation/xcode/distributing-your-app-for-beta-testing-and-releases)

| 需求 | 验收路径 |
| --- | --- |
| 给开发者在指定设备上复现 | 用项目 scheme 安装到测试设备，需要时注册设备并核对 provisioning profile。记录实际 bundle ID、系统版本和构建号。 |
| 给团队或外部测试者试用 | 用 TestFlight 时确认目标 build 已完成处理、分给正确的群组并可下载安装。外部测试按需要通过 TestFlight App Review。 |
| 上架 App Store 或 Mac App Store | 核对归档的版本和 build、App Store Connect 记录、最新提交要求、隐私申报与适用的 App Review Guidelines。Mac App Store 需启用 App Sandbox。将已上传、审核通过与用户可安装分别记为验收状态。 |
| 从网站分发 macOS App | 根据交付格式处理 Developer ID 签名、公证和票据。用真实下载产物验证 Gatekeeper、安装、首次启动与覆盖升级。 |
| 面向组织管理设备或特定地区分发 | 先核对用户群、管理方式、地区、平台和账户资格，再查适用渠道。[Custom Apps](https://developer.apple.com/support/volume-purchase-and-custom-apps/) · [Changes for apps in the European Union](https://developer.apple.com/support/apps-in-the-eu) |

[Distributing apps to your development devices](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices) · [TestFlight](https://developer.apple.com/testflight/) · [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) · [Upcoming Requirements](https://developer.apple.com/support/upcoming-requirements/) · [App Sandbox](https://developer.apple.com/documentation/security/app-sandbox)

## macOS 官网分发

- 对准备交付的 `.app` 检查签名身份、Hardened Runtime、entitlement 和嵌套的 framework、extension 或 helper。`.pkg` 安装包的 Developer ID Installer 身份与 `.app` 的 Developer ID Application 身份分开确认。比较已归档与最终导出的产物，排查导出时重新签名带来的差异。[Inside Code Signing: Provisioning Profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) · [Packaging Mac software for distribution](https://developer.apple.com/documentation/xcode/packaging-mac-software-for-distribution)
- 用 Xcode 导出流程或 `notarytool` 提交，记录公证结果和日志。按 `.zip`、`.dmg` 或 `.pkg` 的交付方式附上公证票据。分发 ZIP 时先把票据附到里面的 `.app` 等支持 stapling 的产物，再重新打包。签名后修改 `Info.plist` 或替换包内文件会破坏签名，变更要回到构建和签名流程。[Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) · [Customizing the notarization workflow](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow)
- 在干净测试机或合适的虚拟机，用真实下载的版本覆盖首次安装与旧版升级。先按用户步骤打开 DMG、复制或运行安装包，再启动应用，检查设置、旧数据和必要权限。若集成 Sparkle，用旧版实际触发更新，检查发布源、更新签名和安装结果。[Packaging Mac software for distribution](https://developer.apple.com/documentation/xcode/packaging-mac-software-for-distribution) · [Sparkle Documentation](https://sparkle-project.org/documentation/)

涉及数字商品、订阅或外部支付时，以提交时适用的 storefront、产品类型与最新审核规则为依据。采用 StoreKit 的路径应覆盖购买、恢复、取消和资格变化。[StoreKit](https://developer.apple.com/documentation/storekit) · [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
