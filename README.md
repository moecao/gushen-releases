# 古神 (Gushen) — 极致性能全栈跨平台影视聚合客户端

> **官方发布仓库**（本仓库提供全平台正式安装包下载与应用内无感自动更新校验清单）。  
> 当前最新版本：**[v8.8.13](https://github.com/moecao/gushen-releases/releases/tag/v8.8.13)**（正式内置 **磁力搜索 + Torznab P2P · 9 大网盘云播 · Mikan 季度新番表 · Stremio 扩展生态**，融合 **Fascon 1.0 True-SoA 原生加速 + Linux 独显 VA-API/DMA-BUF 零拷贝硬解 + macOS 120Hz 原生适配 + GPU 帧冻结零黑屏跳转**）。

---

## 📦 全平台安装包直达下载

可直接点击下方对应系统的安装包一键下载，或前往右侧 **[Releases](https://github.com/moecao/gushen-releases/releases/latest)** 查看完整校验清单（客户端内置自动更新会按系统与架构自动匹配最高可用版本）：

| 平台 | 最新直达下载 | 适用设备与安装说明 |
| :--- | :--- | :--- |
| **🪟 Windows** | [`Gushen_v8.8.13_windows_x64-setup.exe`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_windows_x64-setup.exe) | Windows 10 / 11（64 位一键安装版，仅 ~7.4 MB，调用原生 WebView2） |
| **🤖 Android / 鸿蒙 / TV** | [`Gushen_v8.8.13_android_harmony_arm64-v8a.apk`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_android_harmony_arm64-v8a.apk)<br>[`Gushen_v8.8.13_android_armeabi-v7a.apk`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_android_armeabi-v7a.apk) | 64 位手机 / 平板 / 鸿蒙 HarmonyOS / 主流智能电视（原生遥控器焦点 + 画中画）<br>32 位老旧电视盒子兼容版 |
| **💻 ChromeOS / 模拟器** | [`Gushen_v8.8.13_chromeos_android_x86_64.apk`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_chromeos_android_x86_64.apk) | Intel/AMD Chromebook (ARCVM) 及 **MuMu / 雷电 / 蓝叠 / WSA** 安卓模拟器 |
| **🐧 Arch Linux 专版** | [`Gushen_v8.8.13_arch_x86_64.pkg.tar.zst`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_arch_x86_64.pkg.tar.zst) | Arch / CachyOS / Manjaro：`sudo pacman -U Gushen_v8.8.13_arch_x86_64.pkg.tar.zst` |
| **🐧 Debian / Ubuntu 版** | [`Gushen_v8.8.13_linux_amd64.deb`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_linux_amd64.deb)<br>[`Gushen_v8.8.13_chromeos_linux_arm64.deb`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_chromeos_linux_arm64.deb) | Debian 12+ / Ubuntu 22.04+ / Mint / x86 ChromeOS：`sudo apt install ./Gushen_*.deb`<br>ARM64 Chromebook / 树莓派 / Debian ARM64 |
| **🐧 CentOS / Fedora 版** | [`Gushen_v8.8.13_linux_x86_64.rpm`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_linux_x86_64.rpm) | CentOS Stream 9+ / Rocky / AlmaLinux 9+ / Fedora：`sudo dnf install ./Gushen_*.rpm` |
| **🐧 Linux 通用免安装版** | [`Gushen_v8.8.13_linux_amd64.AppImage`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_linux_amd64.AppImage)<br>[`Gushen_v8.8.13_linux_x86_64.tar.gz`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_linux_x86_64.tar.gz) · [`arm64.tar.gz`](https://github.com/moecao/gushen-releases/releases/download/v8.8.13/Gushen_v8.8.13_linux_arm64.tar.gz) | AppImage 单文件内置完整 GStreamer 媒体框架（赋予执行权限即开即用）及独立二进制包 |
| **🍎 macOS** | [`Gushen_v8.8.12_macos_aarch64.dmg`](https://github.com/moecao/gushen-releases/releases/download/v8.8.12/Gushen_v8.8.12_macos_aarch64.dmg)<br>[`Gushen_v8.8.12_macos_x64.dmg`](https://github.com/moecao/gushen-releases/releases/download/v8.8.12/Gushen_v8.8.12_macos_x64.dmg) | Apple Silicon (M1–M4) 与 Intel Mac（首次打开可执行 `xattr -cr /Applications/古神.app`） |

---

## ✨ 全场景能力一览（v8.8.13）

- **🎬 纯净多仓点播 & 电视直播**：默认纯净空仓启动，一键导入外部多仓/目录热更新、支持手机局域网扫码推仓/遥控、CMS（JSON/XML）、Drpy2 JS 源与自定义 CSS 规则站；电视直播支持 0ms 秒切台与跨零点 EPG 电子节目单。
- **🧲 磁力搜索 + Torznab / P2P 边下边播**：三梯队并发磁力搜索 + Jackett/Prowlarr Torznab 索引器，支持 Base32/Hex InfoHash 互转、`.torrent` 种子兜底、多集季度包单集精准进度、关闭做种不阻塞下载、断点续传与同目录本地字幕自动挂载。
- **☁️ 9 大网盘聚合云播**：覆盖 **夸克、阿里云盘、UC、百度网盘、115、天翼云盘、123 云盘、PikPak、中国移动云盘**；支持分享链接 + 提取码一键粘贴即播、多层嵌套子目录递归展开、应用内原画直连及受限资源自动回退 HLS 云端转码流。
- **🌸 Mikan 蜜柑季度新番表**：支持年份/季度（春/夏/秋/冬）切换、本地「★ 追番」持久化、番剧专属字幕组记忆与全集连续 P2P 播放队列。
- **🧩 Stremio 插件生态**：兼容社区与局域网自建 Stremio `manifest.json` 扩展，支持多季选集、带自定义请求头流本地鉴权代理转发及多扩展外挂字幕聚合。
- **🌐 AI 双语字幕翻译 & WebDAV 同步**：支持视频内封/外挂字幕提取与大模型双语对照翻译，支持全量收藏、历史、扩展与偏好设置的 WebDAV 加密同步。

---

## 🚀 古神核心技术天梯榜（32 项超融合硬核引擎）

古神摒弃了臃肿的 Electron 方案，采用 **100% 纯 Rust 核心（`siyecao-core`）+ Fascon 1.0 True-SoA 原生加速内核 + Tauri v2 极薄原生壳** 架构，深度融合 Cloudflare Pingora、Linkerd、Tokio、Moka、QuickJS、FoldHash、SIMD UTF-8 等顶尖开源工程设计，实现**秒级起播、独显零拷贝硬解、进度条零黑屏秒拖、万级弹幕零掉帧与全平台极低内存占用**。

### S+ 级：架构底座与流媒体核武器

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **1** | **Fascon 1.0 四核 True-SoA + `seq` 原生融合加速内核** | [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) | 64 位桌面端静态内联链接 Fascon 1.0 生成的 C11 列式内核（零 `unsafe`、世代防 ABA、128B 缓存行对齐列式存储与 `POPCNT`/`TZCNT` 硬件位扫描）；实测 65,536 条弹幕固定谓词过滤列计数中位数仅 **227.7 ns**，较 Rust AoS 提速 **69.3×**。 |
| **2** | **Pingora Cut-Through 流式直通 + `/authed/` 二级 HLS 鉴权代理** | 灵感源自 [cloudflare/pingora](https://github.com/cloudflare/pingora) | 本地代理分片引擎采用 `Mutex<Vec<Bytes>>` + `Body::from_stream` 边下边推直通流，首包 TTFB 降至 ~20ms；同时支持同主域凭证隔离与带鉴权头 HLS 主/子播放列表、TS 分片及密钥自动代理重写，直播流实时零陈旧缓存。 |
| **3** | **Tauri v2 全平台单核原生架构** | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | Windows / macOS / Linux / Android 四端共享唯一 Rust 核心库 `siyecao-core`，调用系统原生 WebView 渲染，Windows 安装包仅 ~7.4 MB，常驻内存远低于传统 Electron 客户端。 |
| **4** | **Linux 独显自动拓扑感知 + VA-API / DMA-BUF 零拷贝硬解** | Mesa / GStreamer `gst-plugin-va` / WebKitGTK | 启动自动扫描 `/sys/class/drm` 优选独立显卡，精准注入 `DRI_PRIME=pci-...` 与多架构 `LIBVA_DRIVER_NAME`，提权 `vah264dec`/`vah265dec`/`vavp9dec`/`vaav1dec` 并屏蔽未连接副卡，配合 `HardwareAccelerationPolicy::Always` 常驻 DMA-BUF 零拷贝上屏。 |
| **5** | **macOS Apple Silicon / Intel 原生生命周期与 120Hz ProMotion 管线** | AppKit / WKWebView / VideoToolbox | 严格隔离 `.app` 密封签名与 `Application Support` 缓存目录，支持自更新自动去隔离重签、红叉/`⌘W` 驻留程序坞自动暂停后台视频、点击 Dock 秒级唤醒、触控板无级丝滑调音与原生画中画。 |
| **6** | **Tokio Work-Stealing 异步运行时 + Axum/Hyper 本地代理** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio)<br>[tokio-rs/axum](https://github.com/tokio-rs/axum) | 支撑数百影视站点并发聚合搜索、本地 HLS/MP4/磁力/网盘代理网关、独立网络进程 HTTP 封面加速与局域网手机遥控，高并发下 CPU 调度均匀、零线程饥饿。 |
| **7** | **librqbit 纯 Rust P2P 磁力边下边播 + Torznab 索引网关** | [ikatson/rqbit](https://github.com/ikatson/rqbit) | 原生集成 DHT / uTP / UPnP / 顺序流式下载能力，支持 Base32/Hex 磁力与 `.torrent` 季度包单集选集秒播、断点自动续传及同目录外挂字幕扫描，纯 Rust TLS 无 OpenSSL 依赖。 |
| **8** | **9 大网盘递归目录解析与原画 / HLS 云端转码双模引擎** | 自研纯 Rust 云盘协议栈 | 统一封装夸克/阿里/UC/百度/115/天翼/123/PikPak/移动云盘分享鉴权与多层子目录 BFS 遍历，支持原画直连 Range 拖拽，遇大文件限流自动无缝切换云端多码率 HLS 转码流。 |
| **9** | **Moka W-TinyLFU 并发缓存 + Singleflight 并发合并** | [moka-rs/moka](https://github.com/moka-rs/moka) | 基于 Java Caffeine 论文的 Rust 实现，用于封面图与 VOD HLS 分片缓存；W-TinyLFU 淘汰策略显著提升热点命中率，`try_get_with` 自动合并重复并发请求，杜绝缓存击穿与回源风暴。 |
| **10** | **Wait-Free RCU `ArcSwap` 状态引擎 + 1ns 原子快旗** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 将全局状态读路径升级为无锁 RCU 快照，读操作零锁竞争、零克隆；高频开关镜像为 `AtomicBool`/`AtomicUsize`，读取延迟低至 ~1ns。 |
| **11** | **rquickjs 嵌入式 QuickJS 池化沙箱引擎** | [DelSkayn/rquickjs](https://github.com/DelSkayn/rquickjs) | 原生执行 Drpy2 动态源脚本（完整兼容 CryptoJS Hex/Base64 `WordArray` 加解密与自定义播放请求头），配套运行时对象池、超时中断与内存上限熔断。 |

### S 级：Rust 极限性能与零拷贝黑科技

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **12** | **LLVM `opt-level = 3` + Fat LTO 自动向量化编译** | [rust-lang/rust](https://github.com/rust-lang/rust) | 发布配置开启满血 `opt-level = 3`、`lto = true`、`codegen-units = 1` 与 `strip = true`，允许 LLVM 跨 crate 深度内联与 SIMD 自动向量化，兼顾极限吞吐与精简体积。 |
| **13** | **Linkerd Peak-EWMA 峰值健康调度器** | 灵感源自 [linkerd/linkerd2-proxy](https://github.com/linkerd/linkerd2-proxy) | 针对站点响应延迟与失败率建立峰值指数加权移动平均模型：一旦遭遇超时或 >2× 延迟抖动立即快速降权，恢复期平滑回升，确保聚合搜索与播放线路始终优先命中健康高速源。 |
| **14** | **O(1) Epoch 预编译站点快照索引** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 通过多维配置 Epoch 原子校验维护 `ArcSwapOption<SitesSnapshot>`，将每次路由查询从反序列化 300+ 站点 JSON 降维至 O(1) 哈希索引查找。 |
| **15** | **FoldHash 超高速非加密哈希容器** | [orlp/foldhash](https://github.com/orlp/foldhash) | 封装 `FastMap` / `FastSet` / `FastDashMap` / `FastDashSet` 全面替换热路径默认 SipHash，大幅降低搜索聚合去重、站点路由、弹幕色彩映射与 EPG 频道匹配的 CPU 开销。 |
| **16** | **`simdutf8` SIMD UTF-8 校验 + `memchr` 零拷贝扫描** | [rusticstuff/simdutf8](https://github.com/rusticstuff/simdutf8)<br>[BurntSushi/memchr](https://github.com/BurntSushi/memchr) | 在 x86 (AVX2/SSE) 与 ARM (NEON) 上以向量指令加速 HTTP 响应体、弹幕 XML、EPG 节目表 UTF-8 校验与 BOM 定位，大幅缩短大体积文本解析耗时。 |
| **17** | **DNS Singleflight 合并 + `getifaddrs` 物理网卡识别 + SSRF 防御** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 并发搜索与预热时合并同域名 DNS 查询消除 DNS 风暴；代理层严格拦截私网/回环绕过，同时对用户显式配置的局域网 Torznab / Stremio 服务与物理局域网扫码推仓精准放行。 |
| **18** | **Range Cache 多块连续零拷贝 206 合并流** | [tokio-rs/bytes](https://github.com/tokio-rs/bytes) | 针对大视频（MP4/MKV/网盘直链）的 Range 206 拖拽请求，单次流响应利用 `Bytes::slice` 零拷贝连续拼接多达 8 个 1 MiB 缓存块，实现进度条丝滑秒拖。 |
| **19** | **独立网络进程 HTTP 封面加速通道 + 三级零拷贝缓存** | [tokio-rs/axum](https://github.com/tokio-rs/axum) + `Bytes` | 海报全面走本地受令牌保护的 `/:token/cover` HTTP 通道，绕开 WebView 主线程串行瓶颈与跨域 CSP 限制，配合豆瓣真实封面自愈与确定性本地 SVG 兜底，千张海报秒开不丢图。 |
| **20** | **`tokio-util` `ReaderStream` + `spawn_blocking` 异步磁盘落盘** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 本地缓存播放采用 256 KiB `ReaderStream` 消除逐块堆分配；JSON 索引与封面缓存写入卸载至阻塞线程池，彻底杜绝 Tokio 工作线程磁盘 I/O 毛刺。 |
| **21** | **栈内联零堆分配套件（`compact_str` / `smallvec` / `itoa` / `ryu`）** | [ParkMyCar/compact_str](https://github.com/ParkMyCar/compact_str)<br>[servo/rust-smallvec](https://github.com/servo/rust-smallvec) | 将站点 Key、搜索词、EPG 频道别名、HTTP `Content-Length` 与浮点序列化全部留在栈上完成，显著减少堆分配次数与内存碎片。 |

### A+ 级：流式解析、扩展协议与安全加密栈

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **22** | **`quick-xml` 流式状态机 + 跨零点 EPG & Mikan RSS 引擎** | [tafia/quick-xml](https://github.com/tafia/quick-xml) | 零回溯流式解析 CMS XML、B 站弹幕、Torznab 种子源、Mikan 番剧 RSS 与跨零点 XMLTV 节目单，支持多源 `ETag`/`Last-Modified` 304 零下载复用。 |
| **23** | **Stremio RFC 3986 标准网关与多扩展字幕聚合器** | Stremio Addon Protocol | 原生实现 Catalog / Meta / Stream / Subtitles 全协议栈，支持 Cinemeta 元数据跨插件回退、自定义请求头视频流本地代理包装与外挂字幕自动挂载。 |
| **24** | **`Aho-Corasick` 多模式自动机 + `DashMap` + `parking_lot`** | [BurntSushi/aho-corasick](https://github.com/BurntSushi/aho-corasick)<br>[xacrimon/dashmap](https://github.com/xacrimon/dashmap) | 一次线性扫描完成多关键词广告/敏感分类过滤；分片并发 Map 与轻量自适应锁全面替代标准库高开销锁。 |
| **25** | **纯 Rust `Reqwest` + `Rustls`（HTTP/2 + Brotli/Gzip）** | [seanmonstar/reqwest](https://github.com/seanmonstar/reqwest)<br>[rustls/rustls](https://github.com/rustls/rustls) | 全平台统一使用纯 Rust TLS 栈与 HTTP/2 多路复用，零系统 OpenSSL 依赖，完美兼容 Windows / macOS / Linux / Android 全架构构建。 |
| **26** | **Schwartzian O(N) 排序 + `Arc<[EpgProgram]>` 二分查找 + CSS 选择器池** | [causal-agent/scraper](https://github.com/causal-agent/scraper) | 搜索与选集合并采用 Schwartzian 变换避免重复计算；EPG 节目单支持 `partition_point` O(log N) 定位当前节目；HTML 规则解析内置 256 槽线程局部选择器缓存。 |
| **27** | **系统钥匙串熔断 + `AES-256-CBC + HMAC-SHA256` 加密保险箱** | [RustCrypto](https://github.com/RustCrypto) + 原生凭据库 | Windows 凭据管理器、macOS Keychain（1200ms 熔断）、Linux `secret-tool`（800ms 熔断）与 Android/无桌面环境统一配备 `AES-256-CBC + HMAC-SHA256` 本地加密保险箱，零明文落盘；离线 HLS 支持 AES-128 解密合并与防 LRU 误删保护。 |
| **28** | **AI 大模型批量双语字幕翻译管线** | OpenAI 兼容流式/批量接口 | 自动提取时间轴分批并发翻译为中英/中日双语字幕，内置连接池复用、服务商+模型隔离哈希缓存与部分失败防污染机制。 |

### A 级：前端丝滑交互渲染引擎

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **29** | **进度条 GPU 帧冻结无缝跳转（`#seek-freeze-canvas` + `rVFC`）** | HTML5 `requestVideoFrameCallback` + 硬件快照 | 在跳转前保持当前高清帧快照、遮挡下自动跨越 TS 首帧 PTS 微空洞，待新位置关键帧解码上屏后瞬时解冻，配合拖拽实时预览与单次提交，全程零黑屏闪烁。 |
| **30** | **全窗播放底层 DOM 挂起 + 高刷原生 VSync 弹幕引擎** | Canvas 2D 离屏精灵图 + Wayland/WebKit 合成优化 | 全窗播放自动挂起底层 `#app` 图层并空闲隐藏控制栏/空弹幕画布，让 `<video>` 零遮挡直通独显硬件层；弹幕预渲染为离屏精灵图并严格锁定 60Hz–165Hz 原生垂直同步。 |
| **31** | **直播 0ms 乐观秒切台 & Web Worker 独立解复用** | `hls.js` / `mpegts.js` Worker 管线 | 切换频道 0ms 乐观起播，后台并发测速优选最佳线路；全端开启 Web Worker 将 TS/FLV 解复用与解密移出 UI 主线程，按 `I` 键可实时查看渲染显卡、码率与掉帧率。 |
| **32** | **起播线路对冲预热 + 原生画中画 + 无滚动条滚轮翻页** | 自研前端状态机 + Android/Desktop PiP | 起播自动对次优线路发起 `proxyPrewarm` 对冲预热实现弱网秒切；全端打通桌面端与 Android 8.0+ 原生画中画（PiP）；超宽屏首屏无滚动条时支持滚轮直翻下一页并自动越过源站重复页。 |
