# 🛡️ PurityChecker

**本地运行的节点纯净度与测速工作台** — 零云端上传，四端内置 `Xray-core`，适配 **v2rayN / v2rayNG / Shadowrocket（小火箭）**。

## ✨ 核心特性
- **真实纯净度 + 双出口核对**：基于 `IPPure` 检测欺诈分、住宅/机房、原生/广播属性，同步检测非 CF 出口与双出口分裂。
- **CF 省流模式**：自由选择 TCP 预检 / 下载测速（默认 2MB/3秒）/ 纯净度检测；默认单次报错不重试，支持按低速一键清理。
- **优选与地区反代自动配对**：支持 `result.csv` / 优选 IP / 优选域名批量套模板；拉取 EdgeTunnel 订阅可按节点名称自动纠正并匹配对应地区 `ProxyIP`，跨区出口自动标注 `(入XX)`。
- **已保留订阅跨设备 0 CF 同步**：完整保留原始节点与已测结果，支持 `.json` 快照文件或局域网直传到其他设备复用。
- **全端导入导出与格式互转**：支持剪贴板、`.txt`、小火箭 / v2rayNG 局域网扫码导入及小火箭 ↔ v2rayN 离线格式互转。

## 📦 下载（v1.0）

| 平台 | 安装包 | 说明 |
|---|---|---|
| **Windows 64 位** | [PurityChecker-Windows-x64.exe](https://github.com/amiamii1983/PurityChecker/releases/download/v1.0/PurityChecker-Windows-x64.exe) | 双击即用，内置 Xray |
| **macOS (M 系列)** | [PurityChecker-macOS-arm64.dmg](https://github.com/amiamii1983/PurityChecker/releases/download/v1.0/PurityChecker-macOS-arm64.dmg) | Apple Silicon，内置 Xray |
| **iOS / iPadOS** | [PurityChecker-iOS-iPadOS.ipa](https://github.com/amiamii1983/PurityChecker/releases/download/v1.0/PurityChecker-iOS-iPadOS.ipa) | 未签名 IPA（LiveContainer / TrollStore / Sideloadly） |
| **Android 64 位** | [PurityChecker-Android-arm64.apk](https://github.com/amiamii1983/PurityChecker/releases/download/v1.0/PurityChecker-Android-arm64.apk) | arm64-v8a，内置 Xray |

> 更多校验信息请查看 [Releases (v1.0)](https://github.com/amiamii1983/PurityChecker/releases/tag/v1.0)。

## 🚀 快速使用
1. **首次启动**：
   - **Windows**：双击运行，如遇 SmartScreen 点「更多信息 → 仍要运行」，使用期间保持终端窗口开启。
   - **macOS**：拖入「应用程序」后，若提示“已损坏/无法验证”，在终端执行 `xattr -cr /Applications/PurityChecker.app` 后打开。
   - **Android / iOS**：直接安装或自签安装，打开即可离线测速。
2. **直连测速提醒**：
   - 检测纯净度与下载速度前，**请关闭电脑端 TUN 模式 / Proxifier（或将 `xray` 进程设为直连）以及手机端 VPN**，避免套娃代理导致分数和速度失真。
3. **跨设备局域网导出**：
   - 确保两台设备连同一 Wi-Fi / 热点，在发送端开启 **「局域网/热点共享」** 并保持页面在前台；
   - 接收端扫描导入局域网订阅前请先**关闭本机 VPN**，iPhone 小火箭需在系统设置中开启 **「本地网络」** 权限。
