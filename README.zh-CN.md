<p align="center">
  <img src="assets/AppIcon.png" width="120" alt="Osmos" />
</p>

<h1 align="center">Osmos</h1>

<p align="center">
  <strong>os · m · os</strong> — 让 macOS 与 Windows 如“渗透”般无边界融合的跨屏扩展与桌面协同工具
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/getosmos/osmos/releases/latest">
    <img src="https://img.shields.io/github/v/release/getosmos/osmos?label=Latest&color=2563EB" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/macOS-14%2B%20(Universal)-111827?logo=apple" alt="macOS 14+ Universal" />
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-0EA5E9?logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/UI-English%20%2F%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-6366F1" alt="Bilingual EN/ZH" />
  <img src="https://img.shields.io/badge/Core-Rust%20osmos--core-14B8A6" alt="Rust Core" />
  <img src="https://img.shields.io/badge/Security-X25519%20%2B%20ChaCha20-059669" alt="E2E Encrypted" />
</p>

<p align="center">
  <a href="https://github.com/getosmos/osmos/releases/latest">立即下载最新版本</a> ·
  <a href="https://github.com/getosmos/osmos/releases">历史版本与更新日志</a> ·
  <a href="#三步快速安装">快速上手</a> ·
  <a href="#常见问题-faq">常见问题</a> ·
  <a href="README.md">English Version</a>
</p>

---

> [!NOTE]
> 本仓库仅用于分发 **Osmos** 预编译安装包、使用指南与安全更新签名清单（不含源代码）。

## 为什么是 Osmos？

**Osmos** 取自 *Osmosis*（渗透），也可以拆解为 **`os · m · os`** —— 中间那道折叠的 **`M`**，象征把 macOS 与 Windows 两套操作系统无感桥接在一起。

如果你的桌面上同时摆着 Mac 与 Windows 台式机/笔记本，以往往往需要插采集卡、显卡欺骗器，或者在多套软件之间分别折腾远程桌面、键鼠共享与传文件。**Osmos** 用一套纯软件方案把它们融为一台电脑：

- **Windows 闲置显示器直接变成 Mac 的高清副屏**，不占用 Windows 本机硬件口以外的额外硬件；
- **一套键鼠无缝穿梭两台电脑**，副屏使用 `0ms` 本地硬件光标，手感接近原生直连；
- **单个 Mac 应用窗口可随时拖到 Windows 桌面独立使用**，不用在全屏扩展与单机之间反复切线；
- **声音、剪贴板、图片与大文件全部局域网/网线直连点对点流转**，无需登录云端账号，不经过任何第三方服务器；
- **macOS 与 Windows 双端支持中英文一键实时切换**（默认跟随系统语言，无需重启应用即可即时刷新界面）。

---

## 核心能力全景

- **零硬件超清扩展屏**
  - 原生支持 H.264 与 **HEVC (H.265)** 硬件编解码管线，支持 **1.33× 2K / 1.5× 2.8K / 2.0× 4K 超采样**、锐化（CAS）与全色域（Full Range 0–255）。
  - 提供 **省流流畅 / 均衡办公 / 超清文本 / 发烧无损** 四档一键画质预设，千兆网线直连可跑满 **120fps / 250Mbps**。
  - 支持 **仅用副屏 / 仅用主屏 / 双屏全开 / 暂停让回 Windows** 四种切换模式，一键把屏幕归还 Windows 打游戏或办公。
- **双向键鼠 KVM 与 `0ms` 副屏硬件光标**
  - 可视化多屏拓扑拖拽排布，精准贴合你的真实桌面显示器物理位置。
  - 边缘衔接防误触与防跨屏误抖动设计，支持快捷键一键紧急取回或暂停跨机键鼠控制。
- **应用窗桥（Window Bridge）**
  - 支持将单个 Mac 应用窗口直接从屏幕连接处拖过去，或按 `⌥⌘W` 一键投送至 Windows 桌面作为独立窗口操作、缩放与最小化，随时一键送回 Mac。
- **双向剪贴板 & 按需虚拟文件快传**
  - 文本、富文本、截图与文件双向互通；从 Mac 复制超大文件或文件夹到 Windows 时采用**按需懒加载虚拟文件通道**，粘贴瞬间才发起千兆直传，也支持直接跨屏拖放文件。
- **双向低延迟音频互通**
  - Mac 系统音频通过 `osmos-core` ADPCM 低延迟编码实时推送到 Windows 扬声器，并支持随扩展屏状态自适应切换静音。
- **端到端加密与一键同步升级**
  - 核心通信由双端共享的 Rust 核心库 **`osmos-core`** 驱动，握手采用 **`X25519` 密钥交换**，帧数据采用 **`ChaCha20-Poly1305` AEAD 端到端加密**，并支持 8 位配对码鉴权。
  - 内置 GitHub Releases 自动检查更新（**`SHA-256` + `Ed25519` 数字签名校验**）；Mac 端升级后，还可在应用内一键通过加密通道远程同步升级已连接的 Windows 端。
- **中英双语实时切换**
  - Mac 端可在 **「系统与高级 → 界面语言」** 或顶部工具栏直接切换 `跟随系统 / 简体中文 / English`；Windows 端可在右下角托盘菜单 **「Language / 语言」** 随时切换并自动记忆偏好。

---

## 隐私与安全说明

- **100% 本地直连**：所有屏幕画面、键鼠事件、剪贴板、音频与文件仅在你的局域网或直连网线内点对点传输，**无云端中转、无账号体系、无后台遥测**。
- **可验证更新链路**：每一次版本检查与在线升级均在客户端本地通过内置 Ed25519 公钥校验签名，校验不通过会直接拦截，防止安装包被篡改。

---

## 下载与安装包说明

前往 **[GitHub Releases 最新版本](https://github.com/getosmos/osmos/releases/latest)** 下载：

| 文件名 | 适用对象 | 说明 |
| --- | --- | --- |
| `Osmos-v3.5.0.zip` | **首次安装推荐（双端完整包）** | 内含 `Mac端/Osmos.app`、`解除系统拦截` 脚本、`Windows端/Osmos.exe` 与部署说明文档 |
| `Osmos-mac-v3.5.0.zip` | 仅 macOS 更新 | macOS 通用版主程序（Apple Silicon + Intel），内置 Ed25519 验签自动更新 |
| `Osmos-win-v3.5.0.exe` | 仅 Windows 端 | Windows 10/11 64 位绿色单文件客户端，免安装即开即用 |
| `latest.json` | 自动更新清单 | 供应用内置更新器校验 SHA-256 与 Ed25519 数字签名 |

---

## 系统要求

- **Mac 端**：macOS 14.0（Sonoma）及以上（Apple Silicon M 系列与 Intel 通用）。
- **Windows 端**：Windows 10 / Windows 11 64 位（自动优先调用 D3D11VA 硬件解码，失败自动回退软解；使用 HEVC 高清模式建议确认系统已安装 **「来自设备制造商的 HEVC 视频扩展」**）。
- **网络环境与端口**（同一局域网或千兆网线直连，需放通 Mac 本机防火墙）：
  - `TCP 19840`（主端口，可自定义）：扩展屏视频流、应用窗桥、音频、控制信令与 Win 端同步升级
  - `TCP 19841`（`主端口 + 1`）：双向键鼠（KVM）、硬件光标与剪贴板
  - `TCP 19842`（`主端口 + 2`）：文件快传、按需虚拟文件与跨屏拖放通道
  - `UDP 19843` / Bonjour：局域网零配置自动发现广播

---

## 三步快速安装

### 1. 安装 Mac 端（`Mac端/Osmos.app`）
1. 将 **`Osmos.app`** 拖入 Mac 的 **`应用程序`** 文件夹。
2. **首次打开解除系统拦截**：由于个人独立分发未购买苹果公证证书，首次打开可能提示 *“已损坏，无法打开”* 或 *“无法验证开发者”*：
   - 双击压缩包内附带的 **`首次打开前-解除系统拦截.command`**（或在终端执行 `xattr -cr /Applications/Osmos.app`）后再打开。
3. **授予必需系统权限**：
   - 前往 **系统设置 → 隐私与安全性**，在 **录屏与系统录音** 与 **辅助功能** 中分别添加并勾选 **`Osmos`**。
   - macOS 15+ 首次弹窗询问 **本地网络** 权限时点击 **允许**。

### 2. 运行 Windows 端（`Windows端/Osmos.exe`）
1. 将 **`Windows端`** 文件夹复制到 Windows 桌面或固定目录，双击 **`Osmos.exe`**（绿色免安装，运行后驻留右下角托盘）。
2. 若出现蓝色 SmartScreen 弹窗，点击 **「更多信息」→「仍要运行」**；防火墙提示请允许接入专用/公用网络。
3. 默认 `host=` 留空会自动搜索同一局域网的 Mac；若启用了配对码或使用网线直连指定 IP，可在右键托盘 **「连接设置」** 或使用 `配置IP并启动.bat` 填写。

### 3. 开始协同与后续一键升级
- 首次启动 Mac 端会自动弹出 **4 步新手指引**（随时可点右上角 `?` 重新打开），连接后即可调节扩展屏布局、画质预设与快捷热键。
- 后续版本更新时，在 Mac 端 **「系统与高级」** 检查更新即可自动校验签名并原地替换升级；连接 Windows 后还可直接点 **「一键更新 Win 端」** 完成双端同步升级。

---

## 常用全局快捷键

| 快捷键 | 功能 |
| --- | --- |
| Mac `⌘⌥⇧M` / Win `Ctrl+Alt+Shift+M` | 切换扩展屏（暂停让回 Windows / 恢复 Mac 扩展） |
| Mac `⌘⇧⌥K` / Win `Ctrl+Alt+Shift+K` | 紧急取回 / 暂停跨机键鼠控制 |
| Mac `⌥⌘W` | 将当前聚焦窗口投送到 Windows（或送回 Mac） |
| Win `Ctrl+Alt+Shift+S` | 切换到下一块 Windows 显示器 |
| Win `Ctrl+Alt+Shift+Q` | 完全退出 Windows 端 `Osmos.exe` |

---

## 常见问题（FAQ）

1. **为什么 Mac 打开提示“已损坏，无法打开”或“无法验证开发者”？**
   macOS Gatekeeper 会对未经过苹果商业公证的第三方下载包附加隔离属性（`com.apple.quarantine`）。双击同目录下的 **`首次打开前-解除系统拦截.command`** 或执行 `xattr -cr /Applications/Osmos.app` 即可正常打开。
2. **跨版本更新后扩展屏变成黑屏怎么办？**
   由于二进制签名发生变化，macOS 的录屏权限缓存可能仍绑定在旧版程序上。前往 **系统设置 → 隐私与安全性 → 录屏与系统录音**，选中旧的 `Osmos` 点 **`-`** 删除，再点 **`+`** 重新添加后重启应用即可。
3. **局域网搜索不到，或网线直连超时怎么办？**
   - 检查 Mac 防火墙是否拦截了传入连接（`19840–19842/TCP`、`19843/UDP`）；
   - 若电脑开启了代理软件 **TUN 模式**，请将 `10.0.0.0/8`、`169.254.0.0/16`、`172.16.0.0/12`、`192.168.0.0/16` 加入代理绕过（Bypass）规则；
   - **千兆网线直连**：直接用网线连接两台电脑网口后，在 Mac 端选择 **「自动（优先网线）」** 或 **「网线直连」**，即可跑满 `120fps / 250Mbps`。
4. **Windows 端开启 HEVC 后提示解码失败或黑屏？**
   请确认 Windows 已安装系统或微软商店提供的 **「来自设备制造商的 HEVC 视频扩展」**，或在 Win 托盘菜单切换解码设置 / 在 Mac 端切换为 `H.264` 编码格式。

---

<p align="center">
  <a href="README.md">← Back to English README</a>
</p>
