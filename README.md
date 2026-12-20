# 古神TV（Gushen / SiyecaoTV）

> 当前最新版本：**[v8.8.14](https://github.com/moecao/gushen-releases/releases/tag/v8.8.14)** ｜ 官方全平台安装包下载：**[moecao/gushen-releases](https://github.com/moecao/gushen-releases/releases/latest)**

**古神TV（Gushen）** 是一款极致轻快、默认纯净空仓启动的跨平台高性能 **影视聚合 · 电视直播 · 磁力 P2P 边下边播 · 网盘云播 · 追番与插件生态** 一体化客户端。底层采用 **100% 纯 Rust 共享核心 (`siyecao-core`) + [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) True-SoA 原生列式加速内核 + Tauri v2 极薄原生壳** 构建，一套核心源码同步驱动 **Windows / macOS / Linux（Arch · Debian · Ubuntu · CentOS · Fedora · ARM64）/ Android / 鸿蒙 HarmonyOS / Android TV / ChromeOS** 全平台。

---

## 全场景功能全景（v8.8.14）

| 功能域 | 核心能力说明 |
| :--- | :--- |
| **🎬 多仓点播聚合** | 纯净空仓启动，一键导入 TVBox 多仓 / 单仓 JSON、CMS（JSON/XML）、**Drpy2 JS 动态源**（`rquickjs` 池化沙箱）与自定义 **CSS 选择器规则站**；内置 Linkerd Peak-EWMA 峰值健康路由与豆瓣海报智能补全。 |
| **📺 电视直播 & EPG** | 支持 M3U / TXT 直播源聚合、0ms 乐观秒切台、后台并发线路测速、跨零点 XMLTV 节目单（`ETag` 304 零下载缓存复用）与直播 M3U8 零陈旧缓存实时刷新。 |
| **🧲 磁力搜索 + Torznab P2P** | 内置三梯队并发磁力搜索引擎与 **Jackett / Prowlarr Torznab** 私有/局域网索引器（支持 Base32/Hex InfoHash 互转与 `.torrent` 种子解析）；基于纯 Rust `librqbit` 实现顺序流式边下边播、季度包单集精准选集进度、重启自动续传及同目录外挂字幕自动挂载。 |
| **☁️ 9 大网盘聚合云播** | （测试版开关按需启用）原生支持 **夸克、阿里云盘、UC、百度网盘、115、天翼云盘、123 云盘、PikPak、中国移动云盘**；支持分享链接 + 提取码一键粘贴解析、多层嵌套子目录递归展开、应用内原画直连及受限文件自动回退 HLS 云端转码流播放。 |
| **🌸 Mikan / Bangumi 新番表** | （测试版开关按需启用）支持按年份与季度（春 / 夏 / 秋 / 冬）浏览番剧放送表（Mikan 双镜像竞速 + **Bangumi 国内直连自动容灾** + **AnimeGarden / ACG.RIP** 字幕组种子回退）、本地「★ 追番」持久化、字幕组偏好记忆与全集连续 P2P 播放队列。 |
| **🧩 Stremio 扩展协议** | （测试版开关按需启用）完整兼容社区与局域网自建 Stremio `manifest.json` 插件（Catalog / Meta / Stream / Subtitles），支持多季选集切换、自定义请求头流本地鉴权代理转发、InfoHash 自动挂载公共 Tracker 及多插件外挂字幕聚合。 |
| **🌐 AI 字幕 & 跨端协同** | 支持内封/外挂字幕提取与大模型批量 **AI 双语字幕翻译**（按服务商+模型隔离缓存）、离线 HLS AES-128 解密合并缓存（防 LRU 误删保护）、**WebDAV 加密同步**（含扩展与偏好完整迁移）及局域网手机扫码推仓/遥控。 |

---

## 核心架构与性能亮点

- **Fascon 1.0 四核 True-SoA + `seq` 原生融合引擎**（`fascon-engine/` + `crates/core/src/fascon_bridge.rs`）
  - 64 位桌面端通过 `build.rs` 静态编译内联 [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) 生成的 C11 列式内核（兼容 MSVC / GCC / Clang，零 `unsafe`、世代防 ABA、128B 对齐列式存储与 `POPCNT`/`TZCNT` 硬件位扫描），Android / 32 位目标自动回退纯 Rust 等价实现。
  - 在线热路径常驻 `@sources` 站点健康表；实测 65,536 条弹幕固定谓词过滤列计数中位数仅 **227.7 ns**（对比 Rust AoS `15.79 µs` 提速 **69.3×**）。
- **Pingora Cut-Through 流式直通与鉴权流重写代理**（`crates/core/src/proxy/`）
  - 本地代理边下边推直通流（首包 TTFB ~20ms），配合 `moka` W-TinyLFU 缓存、Singleflight 并发合并与多块连续零拷贝 Range 206 拼接；支持 `/authed/` 同主域凭证隔离与二级 HLS 分片/密钥自动代理重写。
- **Linux 独显自动拓扑感知 + VA-API / DMA-BUF 零拷贝硬解**（`SiyecaoTV-Cross/src-tauri/src/main.rs`）
  - 启动自动扫描 `/sys/class/drm` 优选独立显卡（自动绑定 `DRI_PRIME=pci-...` 与多架构 `LIBVA_DRIVER_NAME`），提权目标独显 `gst-plugin-va`（H.264 / HEVC / VP9 / AV1）并屏蔽未连接副卡，配合 WebKitGTK DMA-BUF 硬件合成与 60Hz–165Hz 原生 VSync 弹幕渲染，按 `I` 键可实时查看渲染显卡与掉帧统计。
- **macOS (Apple Silicon & Intel) 原生生命周期与 120Hz ProMotion 优化**（`crates/core/` + `SiyecaoTV-Cross/`）
  - 严格隔离 `.app` Bundle 与 `~/Library/Application Support` 数据目录，配合 Ad-hoc 密封签名与自更新自动去隔离重签；支持红叉/`⌘W` 驻留 Dock 自动暂停视频、点击 Dock 秒级唤醒、触控板无级调音与原生画中画。
- **GPU 帧冻结零黑屏跳转 & 全端加密凭据保险箱**（`SiyecaoTV-Cross/ui/` + `crates/core/src/cred.rs`）
  - 进度条跳转前通过 `#seek-freeze-canvas` 保持当前帧快照，经 `requestVideoFrameCallback` 确认新关键帧上屏后瞬时解冻，彻底消除 MSE 切进度闪黑屏；敏感凭据在系统凭据库（Windows Credential Manager / macOS Keychain / Linux `secret-tool` 超时熔断）基础上配备 `AES-256-CBC + HMAC-SHA256` 本地加密保险箱兜底，全平台零明文落盘。

---

## 全平台安装包矩阵

| 平台分组 | 产物文件名格式 | 适用系统 / 快速安装说明 |
| :--- | :--- | :--- |
| **🪟 Windows** | `Gushen_v*_windows_x64-setup.exe` | Windows 10 / 11 64 位安装版（NSIS，~7.4 MB，调用原生 WebView2） |
| **🍎 macOS** | `Gushen_v*_macos_aarch64.dmg` / `_x64.dmg` | Apple Silicon (M1–M4) / Intel Mac（首次打开可执行 `xattr -cr /Applications/古神.app`） |
| **🤖 Android / 鸿蒙 / TV** | `Gushen_v*_android_harmony_arm64-v8a.apk`<br>`Gushen_v*_android_armeabi-v7a.apk` | 64 位手机 / 平板 / 鸿蒙 / 主流电视（支持遥控器焦点与原生画中画）<br>32 位老旧电视盒子兼容版 |
| **💻 ChromeOS / 模拟器** | `Gushen_v*_chromeos_android_x86_64.apk` | ChromeOS ARCVM / MuMu、雷电、蓝叠、WSA 模拟器 |
| **🐧 Arch Linux** | `Gushen_v*_arch_x86_64.pkg.tar.zst` | Arch Linux / CachyOS / Manjaro：`sudo pacman -U Gushen_*.pkg.tar.zst` |
| **🐧 Debian / Ubuntu** | `Gushen_v*_linux_amd64.deb`<br>`Gushen_v*_chromeos_linux_arm64.deb` | Debian 12+ / Ubuntu 22.04+ / Mint / x86 ChromeOS：`sudo apt install ./Gushen_*.deb`<br>ARM64 Chromebook / 树莓派 / Debian ARM64 |
| **🐧 CentOS / Fedora** | `Gushen_v*_linux_x86_64.rpm` | CentOS Stream 9+ / Rocky / AlmaLinux 9+ / Fedora：`sudo dnf install ./Gushen_*.rpm` |
| **🐧 Linux 通用包** | `Gushen_v*_linux_amd64.AppImage`<br>`Gushen_v*_linux_{x86_64,arm64}.tar.gz` | 跨发行版免安装单文件版（内置 GStreamer 媒体框架）及独立二进制压缩包 |

---

## 现行源码目录结构

- `crates/core/`：全平台共享唯一 Rust 核心库（流媒体代理、多源聚合、磁力/Torznab、网盘、Mikan、Stremio、缓存、加密保险箱与 IPC 注册表）
- `fascon-engine/`：Fascon 1.0 四核 True-SoA + `seq` 源码（`siyecao_core.fsc`）、生成 C 内核与 MSVC/GCC/Clang C11 运行时
- `SiyecaoTV-Cross/`：跨平台 Tauri v2 主工程、前端 UI 唯一真源（`ui/`）、Android 覆盖层（`android-overlay/`）与全平台打包脚本（`packaging/`）
- `build-win/SiyecaoTV-Rust/`：Windows 本地快速构建壳工程（前端由 `scripts/check-ui-parity.mjs --sync` 自动保持与 `SiyecaoTV-Cross/ui/` 1:1 同步）

---

## 本地开发、质量门禁与全平台构建

```bash
# 1. 版本号一致性、双壳 UI 零差异、IPC 契约校验与前端单元测试
node scripts/sync-version.mjs --check
node scripts/check-ui-parity.mjs --sync
node scripts/check-ipc-contract.mjs
node --test SiyecaoTV-Cross/ui/*.test.js

# 2. Rust 核心库静态检查与全量单测（含架构免疫守卫测试）
cargo clippy -p siyecao-core -p siyecao-tv --all-targets -- -D warnings
cargo test -p siyecao-core

# 3. Arch Linux 原生专版一键构建 (.pkg.tar.zst)
bash SiyecaoTV-Cross/packaging/arch/build-arch.sh

# 4. 本地免 sudo 一键产出除 Apple 外的全平台 11 款发行安装包
bash SiyecaoTV-Cross/packaging/build-all-local.sh
```
