<div align="center">

# 🛡️ PurityChecker · 节点纯净度与测速工作台

**v2rayN / v2rayNG / Shadowrocket（小火箭）本地代理 IP 纯净度检测、双出口一致性防风控核对、优选 IP 模板生成、克制测速与格式互转工具**  
**Windows (64/32位) · macOS (M芯片/Intel) · Ubuntu / Linux (.deb) · Android (ARM64/ARMv7) · iOS / iPadOS 全平台覆盖**  
**全端内置官方 Xray 核心 · 开箱即用 · 100% 本地运行 · 零云端上传 · 完全免费**

[![GitHub Stars](https://img.shields.io/github/stars/amiamii1983/PurityChecker?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/amiamii1983/PurityChecker/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/amiamii1983/PurityChecker?style=for-the-badge&color=0ea5e9)](https://github.com/amiamii1983/PurityChecker/releases)
[![Downloads](https://img.shields.io/github/downloads/amiamii1983/PurityChecker/total?style=for-the-badge&color=10b981)](https://github.com/amiamii1983/PurityChecker/releases)
[![Platforms](https://img.shields.io/badge/全平台-Win%20%7C%20macOS%20%7C%20Linux%20%7C%20Android%20%7C%20iOS-6366f1?style=for-the-badge)](#📥-下载与安装)
[![Local Only](https://img.shields.io/badge/100%25%20本地运行-内置%20Xray%20核心-22c55e?style=for-the-badge)](#🔒-隐私与安全承诺)

👉 **[立即前往 Releases 下载最新全平台安装包（EXE / DMG / DEB / APK / IPA）](https://github.com/amiamii1983/PurityChecker/releases)** 👈

*如果 PurityChecker 帮你筛出了真正干净的住宅 / 原生节点、避开了账号风控坑，欢迎点击右上角 **⭐ Star** 支持一下！*

</div>

---

## 💡 为什么需要 PurityChecker？

- **测出 8 分原生节点，一注册 Google 还是被风控？** 很多 EdgeTunnel / Worker 节点存在**「双出口分裂」**：测 `ippure.com` 等 CF 站点走 ProxyIP 显示 8 分原生，访问 Google / YouTube 等非 CF 站点却悄悄走 Cloudflare 机房出口（`104.28.x.x` / `AS13335`），瞬间变 96 分极度风险！
- **普通测速把自建节点 / Workers 订阅跑爆？** 暴力高并发测速极易瞬间耗尽 Cloudflare 免费额度或触发上游风控。
- **CloudflareST / cfnb 扫出一堆优选 IP 懒得手动拼节点？** 手动一条条替换 IP 和端口导入 v2rayN 太折腾。
- **跨设备导节点太麻烦？** 电脑端测完还要手动复制给 iPhone 小火箭、iPad、安卓手机 / 电视盒子，格式还不兼容，一更新还把旧分组覆盖掉。

**PurityChecker** 正是为解决以上痛点打造的 **本地节点体检与分流筛选工作台**！

---

## ✨ 核心功能亮点

| 模块 | 核心能力 |
| :--- | :--- |
| 🎯 **高精度 IP 纯净度检测** | 接入与 **IPPure 官方同源** 的风险评分体系（`≤15 极纯净` / `16~25 纯净` / `26~50 一般` / `51~70 较高风险` / `>70 极度风险`），清晰标识 **住宅原生 / 住宅广播 / 机房原生 / 机房广播**、真实出口 IP、国家地区与 ASN 运营商。 |
| 🚨 **双出口一致性核对（防伪纯净）** | 测纯净度时自动复用同一 Xray 端口同时核对 **CF 站点出口（IPPure）** 与 **非 CF 站点出口（Google / YouTube 路由）**；一旦发现分裂或非 CF 出口落入 `AS13335 (Cloudflare)`，立刻红标警示 **`双出口·非CF走CF`** 并并排展示两个出口 IP，支持一键筛选 **`单出口一致`** 与 **`非CF出口`**。 |
| 🚀 **优选 IP / `result.csv` 批量套模板** | 内置 **`优选IP / CSV套模板`** 导入页：直接上传 `CloudflareST` 的 `result.csv`、`cfnb` 的 `ip.txt` 或粘贴优选 IP 列表 + 你的 1 条节点模板（自动保留原域名 Host / SNI），支持速度下限过滤、取前 N 条及多端口（`443 / 8443 / 2053 / 2083 / 2087 / 2096`）一键展开导入实测。 |
| 🛡️ **极致克制、护航额度** | **TCP 预检 0 上游消耗** → **纯净度轻量化探测** → **单并发限流测速**（可自定义限流 MB 与超时秒数）；内置 CF 请求预算上限保护，不浪费一丁点流量。 |
| ⚡ **全平台内置官方 Xray 核心** | **Windows / macOS / Linux / Android / iOS 全部内置官方 Xray 核心**，无需安装 Python，即使电脑未安装 v2rayN 也能开箱即用；同时支持强力自动识别本机 v2rayN（含高权限进程、快捷方式及多层嵌套目录）一键同步订阅分组。 |
| 📱 **四端对称导出 & 分组不覆盖** | 自动按 `纯净分 地区 属性 速度` 简短重命名（如 `8分 🇯🇵JP 住宅原生 4.3M`）；支持局域网扫码导入 **Shadowrocket（小火箭）** 与 **v2rayNG**，以及一键复制分享链接给 **v2rayN**；每次导出冻结独立批次快照，彻底解决旧版 v2rayNG 多次导入互相覆盖的问题。 |
| 🔄 **全协议支持 & 离线格式互转** | 支持 `VLESS / VMess / Trojan / Shadowsocks`（全面兼容小火箭专有链接格式），内置纯本地 **「节点格式转换」** 工具（小火箭 ↔ 标准链接 ↔ Base64 订阅离线互转）与 **「已保留订阅」** 快照管理。 |

---

## 📥 下载与安装

前往 [**GitHub Releases**](https://github.com/amiamii1983/PurityChecker/releases) 按设备架构下载对应安装包（**全部内置 Xray 核心，开箱即用**）：

| 平台与架构 | 文件名 | 适用设备与说明 |
| :--- | :--- | :--- |
| **Windows 64 位 (x64)** | `PurityChecker-Windows-x64.exe` | Windows 10 / 11 64 位单文件绿色版，双击即用，免装 Python |
| **Windows 32 位 (x86)** | `PurityChecker-Windows-x86.exe` | 兼容老旧 32 位 Windows 系统的单文件绿色版 |
| **macOS Apple Silicon (M 系列)** | `PurityChecker-macOS-arm64.dmg` | M1 / M2 / M3 / M4 芯片 Mac 原生应用包，拖入「应用程序」即用 |
| **macOS Intel (x86_64)** | `PurityChecker-macOS-x86_64.dmg` | Intel 芯片 Mac 原生应用包，拖入「应用程序」即用 |
| **Ubuntu / Debian Linux (amd64)** | `PurityChecker-Linux-amd64.deb` | Ubuntu 22.04 / 24.04+、Debian 12+ 标准 `.deb` 安装包（带应用菜单图标） |
| **Android 64 位 (ARM64)** | `PurityChecker-Android-arm64.apk` | 主流 64 位安卓手机 / 平板 |
| **Android 32 位 (ARMv7)** | `PurityChecker-Android-armeabi-v7a.apk` | 32 位老旧安卓手机及电视盒子（兼容 Android 7.0+） |
| **iOS / iPadOS (16.0+)** | `PurityChecker-iOS-iPadOS.ipa` | iPhone / iPad 未签名 `.ipa`，内置 libXray 核心 |

### 🖥️ Windows 使用说明（64 位 / 32 位）
1. 双击运行对应架构的 `.exe`，程序会自动启用内置 Xray 核心（若检测到本机 v2rayN 则同时支持一键同步本地订阅），并自动在浏览器打开 `http://127.0.0.1:8787`。
2. **使用期间请保持终端窗口开启**；关闭窗口即可彻底停止本地服务，不驻留后台进程。
3. 首次运行若弹出 Windows SmartScreen 蓝色提示框，点击 **「更多信息 → 仍要运行」** 即可。

### 🍎 macOS 使用说明（M 芯片 / Intel）
1. 按芯片下载 `arm64.dmg`（M1~M4）或 `x86_64.dmg`（Intel），打开后将 **`PurityChecker.app`** 拖入 `Applications（应用程序）`。
2. 因个人免费分发未购买 Apple 开发者公证证书，**首次打开若提示「已损坏」或「无法验证开发者」**，请打开「终端」执行以下命令放行后再次双击打开：
   ```bash
   xattr -cr /Applications/PurityChecker.app
   ```
3. 启动后会自动打开工作台网页并在顶部状态栏显示盾牌图标，点击状态栏图标可随时重新打开网页或一键退出服务。

### 🐧 Ubuntu / Debian Linux 使用说明（`.deb`）
1. 下载 `PurityChecker-Linux-amd64.deb`，双击用软件中心安装，或在终端执行：
   ```bash
   sudo apt install ./PurityChecker-Linux-amd64.deb
   ```
2. 安装完成后，可在桌面 **应用程序菜单** 点击 **PurityChecker** 图标启动，或在终端直接运行：
   ```bash
   puritychecker
   ```
3. 桌面环境会自动打开 `http://127.0.0.1:8787`；如在无桌面服务器运行，直接通过终端显示的局域网地址访问即可。卸载命令：`sudo apt remove puritychecker`。

### 📱 Android / iOS 使用说明
- **Android**：64 位主流手机/平板选 `PurityChecker-Android-arm64.apk`；32 位老旧手机或电视盒子（如当贝盒子等）选 `PurityChecker-Android-armeabi-v7a.apk`（支持 Android 7.0+）。如系统提示「未知来源应用」，允许安装即可。
- **iOS / iPadOS**：未签名 `.ipa`，支持 **LiveContainer + SideStore**（推荐）、**TrollStore（巨魔商店）** 或电脑端 **Sideloadly / AltStore** 签名安装。

---

<a id="direct-test-guide"></a>
## 🌐 直连测试配置指南（使用 TUN / Proxifier 必看）

> [!IMPORTANT]
> **节点纯净度与测速必须使用「直连测试」**！PurityChecker 会由本机直接启动独立 Xray 进程连接待测节点；如果此时系统同时开启了 **TUN 虚拟网卡（全局接管）** 或 **Proxifier（全局进程劫持）**，待测节点的流量会被**二次套娃代理**，导致延迟和速度严重失真，甚至出现「所有不同节点测出的出口 IP 和纯净分全部一模一样」的误判。

### ✅ 最省心方案（推荐，零配置）
- **电脑端（Windows / macOS / Linux）**：测试节点期间，**暂时关闭代理软件的 `TUN 模式`**（切回普通的「系统代理」或「清除系统代理」即可）并**暂停/退出 Proxifier**。  
  PurityChecker 内部测速默认直连、不走系统 HTTP 代理，因此在普通「系统代理」模式下：**你一边照常翻墙浏览网页，一边也能 100% 直连精准测节点，互不干扰！**
- **手机 / 平板端（Android / iOS）**：移动端已内置 Xray 核心，检测前请**先断开手机上的 VPN / Shadowrocket（小火箭）/ v2rayNG 连接**，测完导出后再开启。

### 🔧 进阶方案：保持 Proxifier 开启时如何配置直连？
如果你习惯全程开着 **Proxifier（Windows / macOS）**，请添加一条**置顶直连规则**：
1. 打开 Proxifier → 菜单 **`Profile`** → **`Proxification Rules...`**（代理规则）。
2. 点击 **`Add...`** 新增一条规则，并**拖动到规则列表最顶部（优先级最高）**：
   - **Name**：`PurityChecker Direct`
   - **Applications（目标进程）**：
     - **Windows**：`xray.exe; PurityChecker-Windows-x64.exe; PurityChecker-Windows-x86.exe`（如自行重命名过 `.exe`，请一并填入新文件名）
     - **macOS**：`xray; purity-engine; PurityChecker`
   - **Target hosts**：`Any`（同时确保列表顶部已有 `127.0.0.1; localhost` 对应 `Direct`，保证浏览器访问 `http://127.0.0.1:8787` 直连不走代理）
   - **Action**：选择 **`Direct`（直连）**
3. 保存生效即可。
   - *小提示*：如果你需要用「远程订阅链接」一键拉取被墙订阅，只需确保本机能拉取该订阅 URL（或先用 v2rayN 同步本地库）；**点击「TCP 预检 / 测纯净度 / 测速」时，务必确保 `xray` 进程命中 `Direct` 规则**。

### 🔧 进阶方案：使用 v2rayN / Clash / Mihomo TUN 模式时如何配置？
- **v2rayN（TUN 模式）**：
  - **推荐做法**：测试前取消勾选主界面底部的 **「启用 Tun」**（仅保留系统代理），测完再重新勾选。
  - **规则放行做法**：若希望开着 TUN 直接测，可进入 v2rayN **`设置` → `路由设置`**，在当前路由规则最顶部新增一条 `direct`（直连）规则，按进程名（Process）匹配并放行：
    - Windows：`xray.exe`、`PurityChecker-Windows-x64.exe`、`PurityChecker-Windows-x86.exe`
    - macOS：`xray`、`purity-engine`、`PurityChecker`
    - Linux：`xray`、`puritychecker`
- **Clash Verge / Mihomo / FlClash（TUN 模式）**：
  - 推荐测试前先关闭 **TUN 模式**（保留「系统代理」即可）；或在自定义规则顶部加入 `PROCESS-NAME` 指向 `DIRECT`：
    ```yaml
    # Windows
    - PROCESS-NAME,xray.exe,DIRECT
    - PROCESS-NAME,PurityChecker-Windows-x64.exe,DIRECT
    - PROCESS-NAME,PurityChecker-Windows-x86.exe,DIRECT
    # macOS / Linux
    - PROCESS-NAME,xray,DIRECT
    - PROCESS-NAME,purity-engine,DIRECT
    - PROCESS-NAME,PurityChecker,DIRECT
    - PROCESS-NAME,puritychecker,DIRECT
    ```
- **注意冲突**：请勿同时开启 **TUN 模式** 与 **Proxifier**，二者分别在网卡层和进程层接管流量，极易引发路由死循环或直连失效。

### 🔍 1 秒自检：怎么确认自己现在是「真直连」？
- 勾选 **3～5 个不同地区** 的节点测一次纯净度：
  - ✅ **真直连正常**：每个节点测出的 **出口 IP 与地区各不相同**，与节点实际落地一致。
  - ❌ **被 TUN / Proxifier 套娃劫持了**：多个不同地区节点测出来的 **出口 IP 完全一模一样**（或全部显示成你当前正在挂着的代理节点 IP），此时请按上面步骤关闭 TUN 或将 `xray` 进程加入 `Direct` 后重测。
- 另外，将筛选好的纯净节点扫码导入手机小火箭或安卓 v2rayNG 后，记得关闭旧云端订阅的自动更新，出门脱离 Wi-Fi 也能稳定使用本地节点。

---

## 🔒 隐私与安全承诺

- **100% 本地闭环**：所有节点解析、SQLite 缓存、Xray 探测与格式转换全部在您的本机运行，**零任何遥测、零云端上传**，您的订阅地址和节点信息绝不会离开自己的设备。
- **校验透明**：每个 Release 版本均附带官方 **SHA-256** 校验码，下载后可自行核对文件完整性。
- **使用声明**：本工具仅用于网络连通性诊断、代理链路质量评估与 IP 风险自检，请严格遵守所在地区法律法规。

---

## 🌟 作者的其他精选项目

如果这款工具帮你省了大把折腾时间，也欢迎看看我的另外两款免费作品，觉得好用别忘了顺手点个 ⭐ **Star**：

| 项目 | 简介 | 支持平台 |
| :--- | :--- | :--- |
| 🛡️ **[PurityChecker](https://github.com/amiamii1983/PurityChecker)** | **节点纯净度与测速工作台（本项目）** — IP 纯净度检测、双出口防风控核对、优选 IP 模板生成、克制测速与全平台内置 Xray | Win / Mac / Linux / Android / iOS |
| ⚡ **[iosdm](https://github.com/amiamii1983/iosdm)** | **轻量原生 iOS / iPadOS 多线程断点续传下载器** — 支持 MediaFire / Google Drive / GitHub 等海外网盘直链解析、自动跟随代理分流、空闲零耗电 | iOS / iPadOS |
| 🐟 **[Fish-Puzzle](https://github.com/amiamii1983/Fish-Puzzle)** | **小鱼方块** — 完全免费无广告的经典「街霸方块」复刻，支持竖横屏与本地双人 Wi-Fi 联机对战 | Android / iOS / Chrome / Edge |

---

## ❤️ 支持作者

本项目完全免费、无广告，业余时间持续迭代打磨全平台体验。  
如果 **PurityChecker** 帮到了你，欢迎点亮右上角 **⭐ Star** 让更多朋友看到；若愿意请作者喝杯咖啡，将是我持续免费更新的最大动力，衷心感谢！

<div align="center">
  <img width="240" alt="赞赏码" src="https://github.com/user-attachments/assets/112d50c3-323b-47da-b5c9-3787c4e6e36c" />
  <br /><sub><b>微信 / 支付宝赞赏支持，感谢您的每一份鼓励 ❤️</b></sub>
</div>
