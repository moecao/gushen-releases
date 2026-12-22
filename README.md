# 古神TV（Gushen / SiyecaoTV）

> 当前最新版本：**[v8.8.16](https://github.com/moecao/gushen-releases/releases/tag/v8.8.16)** ｜ 官方全平台安装包下载：**[moecao/gushen-releases](https://github.com/moecao/gushen-releases/releases/latest)**
>
> **不是又一个套壳播放器，而是一台把性能、协议兼容度与黑金影院审美压榨到极致的跨平台影音引擎。**

**古神TV（Gushen）** 是一款极致轻快、默认纯净空仓启动的全场景 **影视多仓聚合 · 0ms 秒切电视直播 · 纯 Rust P2P 磁力边下边播 · 9 大网盘直连云播 · Mikan/Bangumi 追番 · Stremio 扩展生态 · AI 双语字幕** 一体化客户端。底层采用 **Rust 共享唯一核心 (`siyecao-core`) + [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) 四核 True-SoA 原生列式加速内核 + Pingora Cut-Through 流式直通代理 + Tauri v2 极薄原生壳** 打造，**一套核心源码**同步征服 **Windows / macOS / Linux（Arch · Debian · Ubuntu · CentOS · Fedora · ARM64）/ Android / 鸿蒙 HarmonyOS / Android TV / ChromeOS** 全生态。

---

## 为什么古神TV断层领先？

- **🔥 一套 Rust 核心打通 7 大操作系统**：业务逻辑 100% 沉淀在 `crates/core/`，改一次核心，Windows / macOS / Linux / Android / 鸿蒙 / TV / ChromeOS 全端同步进化，拒绝多端分裂与功能缩水。
- **⚡ Fascon 1.0 True-SoA 原生列式内核 + 硬件位扫描**：64 位桌面端通过 `build.rs` 静态编译内联 [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) 生成的 C11 四核列式内核，配备世代防 ABA、128B 对齐存储与 `POPCNT`/`TZCNT` 硬件位扫描，Android / 32 位目标无缝回退纯 Rust 等价实现；在线热路径常驻 `@sources` 站点健康表，实测 65,536 条弹幕固定谓词过滤列计数中位数仅 **227.7 ns**（对比 Rust AoS `15.79 µs` 提速 **69.3×**）。
- **🚀 Pingora Cut-Through 零等待直通代理**：本地流媒体代理边下边推（首包 TTFB ~20ms），叠合 `moka` W-TinyLFU 热缓存、Singleflight 并发合并与多块连续零拷贝 HTTP Range 206 拼接；支持 `/authed/` 同主域凭证隔离与二级 HLS 分片/密钥自动代理重写，冷启动、拖动、切源全程丝滑不卡顿。
- **🎬 GPU 帧冻结跳转，彻底告别 MSE 闪黑屏**：进度条拖动前通过 `#seek-freeze-canvas` 锁住当前关键帧快照，等待 `requestVideoFrameCallback` 确认新帧真正上屏后再无感解冻，实现媲美本地原生播放器的无黑闪拖动体验。
- **✨ 影院级黑曜石与香槟金美学（Obsidian & Champagne Gold）**：全面肃清遗留杂色与紫色光晕，以 `#0b0c10` 高对比深墨画布、`#d4a853` / `#f7dc88` 拉丝鎏金高光、1px 镜面发丝边框与毛玻璃悬浮层，打造 Apple TV+ / Linear / Raycast 级桌面观影质感，同时原生兼容 `html[data-perf="low"]` 低配降级与 `prefers-reduced-motion` 无障碍减动效。
- **🛡️ 工业级契约防线与零 Panic 工程**：121 条 IPC 通道 1:1 自动化守卫、9 条事件端到端校验、双壳 UI 55 个文件 SHA-256 零漂移同步、流式 `quick-xml` 限深解析、正则 `LazyLock` 编译期复用，以及系统凭据库 + `AES-256-CBC + HMAC-SHA256` 双保险加密保险箱。

---

## 全场景功能核武器清单（v8.8.16）

| 功能域 | 旗舰级能力细节 | 默认状态 |
| :--- | :--- | :--- |
| **🎬 多仓点播聚合** | 纯净空仓启动，一键导入 TVBox 多仓 / 单仓 JSON、CMS（JSON/XML）、**Drpy2 JS 动态源**（`rquickjs` 池化沙箱高速执行）与自定义 **CSS 选择器规则站**；内置 Linkerd Peak-EWMA 峰值健康路由实时淘汰慢源/死源，自动豆瓣海报智能补全 + 分级负缓存（死链 600s / 瞬时失败 6s）+ `moka` Singleflight 并发去重，千人同刷不雪崩。 | 默认开启 |
| **📺 0ms 秒切电视直播 & EPG** | 支持 M3U / TXT 直播源聚合、**0ms 乐观秒切台**、后台并发多线路测速、跨零点 XMLTV 节目单（`ETag` / `If-Modified-Since` HTTP 304 条件复用省流量加速）、直播 M3U8 零陈旧缓存实时刷新，叠加黑金毛玻璃 EPG 节目提醒横幅、置顶收藏频道与左侧金色激活条。 | 默认开启 |
| **🧲 三梯队磁力搜索 + Torznab P2P 边下边播** | 内置三梯队并发磁力搜索引擎与 **Jackett / Prowlarr Torznab** 私有/局域网索引器（单遍流式 `quick-xml` 解析、Base32/Hex InfoHash 互转与 `.torrent` 种子解析）；基于纯 Rust `librqbit` 实现顺序流式边下边播、季度包单集精准选集进度、重启断点自动续传与同目录外挂字幕自动挂载。 | 默认关闭（设置 → 测试功能手动开启，`showBetaMagnetSearch`） |
| **☁️ 9 大网盘聚合原画云播** | 一网打尽 **夸克、阿里云盘、UC、百度网盘、115、天翼云盘、123 云盘、PikPak、中国移动云盘**；分享链接 + 提取码一键粘贴秒解析、多层嵌套子目录递归展开、应用内原画直连播放，受限文件智能回退 HLS 云端转码流，全链路丝滑无割裂。 | 默认关闭（设置页按需启用） |
| **🌸 Mikan / Bangumi 新番追番矩阵** | 按年份与四季（春 / 夏 / 秋 / 冬）全景浏览番剧放送表（Mikan 双镜像竞速 + 单遍流式 `quick-xml` RSS 解析 + **Bangumi 国内直连自动容灾** + **AnimeGarden / ACG.RIP** 字幕组种子回退）；支持本地「★ 追番」持久化、字幕组偏好记忆与全集连续 P2P 播放队列。 | 默认关闭（设置页按需启用） |
| **🧩 Stremio 社区扩展生态** | 完整兼容社区与局域网自建 Stremio `manifest.json` 插件（Catalog / Meta / Stream / Subtitles），支持多季选集无缝切换、自定义请求头流本地鉴权代理转发、InfoHash 自动挂载公共 Tracker 以及多插件外挂字幕自动聚合。 | 默认关闭（设置页按需启用） |
| **🌐 AI 双语字幕 · 离线解密 · 跨端协同** | 支持内封/外挂字幕提取与大模型批量 **AI 双语字幕翻译**（按服务商 + 模型独立隔离缓存，不串台、不重复计费）；离线 HLS AES-128 解密合并缓存（防 LRU 误删保护）；**WebDAV 加密同步**（完整迁移配置、扩展与偏好）；局域网手机扫码一键推仓与遥控操作。 | 默认开启 |
| **⌘K 极速命令面板 & 悬浮迷你小窗** | Raycast / Linear 级 `⌘K` / `Ctrl+K` 全局命令面板，盲打直达全网/磁力搜索、继续观看续播、黑金流光/极速省电一键切换、检查追更、**一键检查版本更新**、**平滑回顶**、Torznab 索引管理与手机扫码遥控；独立黑金 HUD 悬浮迷你小窗支持跨 Wayland / X11 / Windows / macOS 诚实置顶策略与完整无障碍语义。 | 默认开启 |

---

## 世界级黑金影院视觉体系（Obsidian & Champagne Gold）

- **全链路纯化黑曜石与香槟金令牌**（`theme-gushen.css` · `index.html` · `pages.css`）：从顶部 `gushen-sigil` 金属拉丝三段金品牌徽标 SVG 到环境光、滚动条、顶部切换器、角标、命令面板触发器、加载圆环、设置卡片渐变与 `3px` 香槟金标题引导条、卡片扫光与按钮投影，彻底清零全部遗留深绿/祖母绿/紫调/玫红杂色，统一收敛为 `#0b0c10` 深墨 + `#d4a853` / `#f7dc88` 香槟鎏金体系。
- **玻璃拟态悬浮层与镜面发丝质感**（`css/live-epg.css` · `css/magnet.css` · `css/pages.css` · `css/player.css`）：
  - EPG 节目提醒横幅（`.epg-reminder-banner`）与自动更新悬浮卡（`.update-float-card`）全面升级为深墨毛玻璃（`backdrop-filter: blur(18px) saturate(135%)`）+ 顶部香槟金镜面内高光边。
  - 磁力详情主视觉卡（`.magnet-hero`）与结果条目（`.magnet-list-item`）具备微妙上浮阻尼（`translateY(-1px)`）、金色发丝描边与渐变进度条；置顶直播频道（`.channel.pinned`）与 EPG 进度条统一采用黑金渐变高光。
  - 设置页配备 `40×22` 胶囊拟物开关与自定义 `4px` / `14px` 黑金渐变滑块；播放器进度条扩展至 `24px` 透明点击热区，黑金渐变已播条、香槟金 A-B 循环选区标记搭配深墨金边毛玻璃悬停时间戳提示；播放器快捷键速查弹窗升级立体实体键帽质感（`linear-gradient(180deg, #1b1d24, #101116)` + 金色发丝边框 + 底部实体投影）。
- **精密排版、全端适配与无障碍满分细节**：
  - 全局启用 `font-variant-numeric: tabular-nums` 精密对齐时间戳、播放进度、状态徽章、下载速度与进度计数（并配备定制香槟金 `::selection` 文本选区高亮）（`.download-meta` / `.status-pill` 同步收敛柔和琥珀/绯红语义色）；空仓首页内置全场景核武器特性导览卡片；详情简介采用 `68ch` 黄金阅读行宽。
  - 覆盖 `<=768px` / `<=520px` 移动端断点（EPG/更新悬浮卡全宽贴边适配 `env(safe-area-inset-bottom)` 全面屏安全区，磁力主视觉卡与操作区窄屏自适应重排）、跨平台锐利字体抗锯齿与 `scroll-margin-block: 84px 48px` TV 遥控器防裁切滚动边距；补齐 `.ch-act-btn`、`.hot-chip`、`.actor-chip`、`.magnet-list-item` 的 `:focus-visible` 金色焦点环及全页面 `aria-*` 语义。
  - 全站清零 `transition: all`，全部按钮（`.btn`）升级为 GPU 合成友好精确属性过渡、按压微缩阻尼（`scale(0.98)`）与香槟金立体高光主按钮；所有过渡与微光动画严格响应 `html[data-perf="low"]` 低配性能模式与 `@media (prefers-reduced-motion: reduce)`，低配老电视与高刷旗舰桌面同样丝滑。

---

## 硬核架构与性能优化底座

- **共享 Rust 核心 + 双极薄 Tauri v2 原生壳**：`crates/core` 统一驱动 `SiyecaoTV-Cross`（macOS / Linux / Android / Windows 主工程）与 `build-win/SiyecaoTV-Rust`（Windows 本地快速构建壳）；双壳统一接入 `RunEvent::ExitRequested` → `core::mark_shutting_down()` 退出生命周期，关闭后零代理残留、零僵尸线程。
- **窄 FFI 安全边界与零 Panic 工程**：业务逻辑保持安全 Rust，仅在 `fascon_bridge.rs`、`power.rs`、`cred.rs` 等极窄边界隔离 `unsafe` 并附完整 `// SAFETY:` 不变量注释；`torznab/` 与 `mikan/` 统一使用单遍流式 `quick-xml`（共享 `xml_stream.rs` 实体解码与 `DEFAULT_MAX_DEPTH` 防爆栈）；`update.rs` 正则全面收敛为 `std::sync::LazyLock<Regex>`、`parse.rs` / `drpy` / `css_rule` 共享 `compile_custom_is_video` 动态正则有界正负缓存（64 条上限，跨三大解析引擎零重复编译、防无效规则抖动），纯函数版本比较、Windows 保留名/文件名安全校验与产物匹配独立抽离至 `crates/core/src/update_match.rs`。
- **Linux 独显感知与 macOS 原生打磨**：Linux 启动自动扫描 `/sys/class/drm` 优选独显（自动配置 `DRI_PRIME` 与 `LIBVA_DRIVER_NAME`），打通 AMD / Intel VA-API + WebKitGTK DMA-BUF 硬件合成（按 `I` 键查看实时显卡与掉帧统计）；macOS 严格隔离 `.app` Bundle 与 `~/Library/Application Support` 数据目录，支持 Ad-hoc 密封签名、红叉/`⌘W` 驻留 Dock 自动暂停与原生画中画。
- **双保险加密凭据保险箱**：敏感令牌与密码优先托管至系统原生凭据库（Windows Credential Manager / macOS Keychain / Linux `secret-tool`），无系统钥匙串环境自动启用 `AES-256-CBC + HMAC-SHA256` 本地加密保险箱兜底。

---

## 工程契约防线

| 校验脚本 | 覆盖范围与守卫规则 |
| :--- | :--- |
| **`scripts/check-ipc-contract.mjs`** | 端到端校验 **121 条 IPC 调用通道** 1:1 匹配、**9 条事件** 后端发送点，以及 `FEATURE_FLAG_DEFAULTS` / `isFeatureEnabled()` 与后端 `crates/core/src/state/mod.rs` 的 **4 个 `showBeta*` 开关默认值** 一致性，杜绝绕过统一封装的裸属性判断。 |
| **`scripts/check-ui-parity.mjs`** | 校验并一键同步 `SiyecaoTV-Cross/ui/` 与 `build-win/SiyecaoTV-Rust/ui/` 全部 **55 个前端文件** 的 SHA-256 完全一致，杜绝双壳界面漂移。 |
| **`scripts/sync-version.mjs --check`** | 校验跨平台包配置与 Rust / Tauri 版本号严格同步（当前 `v8.8.16`）。 |

---

## 全平台安装包矩阵

| 平台分组 | 产物文件名格式 | 适用系统 / 快速安装说明 |
| :--- | :--- | :--- |
| **🪟 Windows** | `Gushen_v*_windows_x64-setup.exe` | Windows 10 / 11 64 位安装版（NSIS，~7.4 MB，调用原生 WebView2，轻盈如羽） |
| **🍎 macOS** | `Gushen_v*_macos_aarch64.dmg` / `_x64.dmg` | Apple Silicon (M1–M4) / Intel Mac（首次打开可执行 `xattr -cr /Applications/古神.app`） |
| **🤖 Android / 鸿蒙 / TV** | `Gushen_v*_android_harmony_arm64-v8a.apk`<br>`Gushen_v*_android_armeabi-v7a.apk` | 64 位手机 / 平板 / 鸿蒙 / 主流电视（支持遥控器焦点与原生画中画）<br>32 位老旧电视盒子兼容版 |
| **💻 ChromeOS / 模拟器** | `Gushen_v*_chromeos_android_x86_64.apk` | ChromeOS ARCVM / MuMu、雷电、蓝叠、WSA 模拟器 |
| **🐧 Arch Linux** | `Gushen_v*_arch_x86_64.pkg.tar.zst` | Arch Linux / CachyOS / Manjaro：`sudo pacman -U Gushen_*.pkg.tar.zst` |
| **🐧 Debian / Ubuntu** | `Gushen_v*_linux_amd64.deb`<br>`Gushen_v*_chromeos_linux_arm64.deb` | Debian 12+ / Ubuntu 22.04+ / Mint / x86 ChromeOS：`sudo apt install ./Gushen_*.deb`<br>ARM64 Chromebook / 树莓派 / Debian ARM64 |
| **🐧 CentOS / Fedora** | `Gushen_v*_linux_x86_64.rpm` | CentOS Stream 9+ / Rocky / AlmaLinux 9+ / Fedora：`sudo dnf install ./Gushen_*.rpm` |
| **🐧 Linux 通用包** | `Gushen_v*_linux_amd64.AppImage`<br>`Gushen_v*_linux_{x86_64,arm64}.tar.gz` | 跨发行版免安装单文件版（内置 GStreamer 媒体框架）及独立二进制压缩包 |

---

## 现行源码目录结构

- `crates/core/`：全平台共享唯一 Rust 核心库（流媒体代理、多源聚合、磁力/Torznab、网盘、Mikan、Stremio、缓存、更新匹配 `update_match.rs`、加密保险箱与 IPC 注册表）
- `fascon-engine/`：Fascon 1.0 四核 True-SoA + `seq` 源码（`siyecao_core.fsc`）、生成 C 内核与 MSVC/GCC/Clang C11 运行时
- `SiyecaoTV-Cross/`：跨平台 Tauri v2 主工程、前端 UI 唯一真源（`ui/`）、Android 覆盖层（`android-overlay/`）与全平台打包脚本（`packaging/`）
- `build-win/SiyecaoTV-Rust/`：Windows 本地快速构建壳工程（前端由 `scripts/check-ui-parity.mjs --sync` 自动保持与 `SiyecaoTV-Cross/ui/` 1:1 同步）

---

## 本地开发、质量门禁与全平台构建

```bash
# 1. 版本号一致性、双壳 UI 零差异、IPC 与功能开关契约校验、前端单元测试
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
