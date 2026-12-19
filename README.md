# 单量记数 · iOS

「骑手记单 / 单量记数」的 iOS 壳工程（WKWebView + Vision 离线 OCR）。页面本体与安卓版、网页版是同一份 `index.html`。

- 构建产物（未签名 ipa）：本仓库 **Releases** 页，每次自动构建都会附上 ipa、日志、源码 zip。
- 触发构建：修改仓库文件推送，或在 **Actions → Build IPA → Run workflow** 手动跑。
- 装到 iPhone：电脑装 [Sideloadly](https://sideloadly.io)，数据线连上，选 ipa + 自己的 Apple ID，Start；首次打开需在「设置 → 通用 → VPN 与设备管理」里信任该开发者。免费 Apple ID 签的包 7 天过期，到期重签一次即可（覆盖安装，数据不丢）。

工程源码同时作为 Release 附件 `RiderApp-ios-src.zip` 提供，用 Xcode 15+ 打开 `RiderApp.xcodeproj` 即可在有 Mac 时本地 Archive。

> 工作流构建用的源码包与页面来自固定 CDN 直链（见 `.github/workflows/build-ipa.yml` 的 `env`），换新版本时改那两个地址即可。
