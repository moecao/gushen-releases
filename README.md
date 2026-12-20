# 古神 (Gushen) — 极致性能跨平台影视聚合客户端

> **官方发布仓库**（本仓库提供全平台正式安装包下载与自动更新校验清单）。  
> 当前最新版本：**[v8.8.11](https://github.com/moecao/gushen-releases/releases/tag/v8.8.11)**（Fascon 1.0 True-SoA 原生加速 + Linux 独显 VA-API/DMA-BUF 零拷贝硬解 + 进度条帧冻结零黑屏跳转 + 全平台 11 款安装包齐发）。

请前往右侧 **[Releases](https://github.com/moecao/gushen-releases/releases/latest)** 下载对应系统的最新安装包：

| 平台 | 安装包格式 | 适用设备与安装说明 |
| :--- | :--- | :--- |
| **🪟 Windows** | `Gushen_v8.8.11_windows_x64-setup.exe` | Windows 10 / 11 (64位一键安装版，仅 ~7.3 MB，调用系统原生 WebView2) |
| **🤖 Android / 鸿蒙 / TV** | `Gushen_v8.8.11_android_harmony_arm64-v8a.apk`<br>`Gushen_v8.8.11_android_armeabi-v7a.apk` | 64 位手机 / 平板 / 鸿蒙 HarmonyOS / 主流智能电视（原生支持遥控器焦点导航）<br>32 位老旧电视盒子兼容版 |
| **💻 ChromeOS / 模拟器专版** | `Gushen_v8.8.11_chromeos_android_x86_64.apk` | Intel/AMD Chromebook (ARCVM) 及电脑 **MuMu / 雷电 / 蓝叠 / WSA** 安卓模拟器 |
| **🐧 Arch Linux 专版** | `Gushen_v8.8.11_arch_x86_64.pkg.tar.zst` | Arch / CachyOS / Manjaro：`sudo pacman -U Gushen_v8.8.11_arch_x86_64.pkg.tar.zst` |
| **🐧 Debian / Ubuntu 版** | `Gushen_v8.8.11_linux_amd64.deb`<br>`Gushen_v8.8.11_chromeos_linux_arm64.deb` | Debian 12+ / Ubuntu 22.04+ / Mint / x86 ChromeOS：`sudo apt install ./Gushen_*.deb`<br>ARM 芯片 Chromebook / 树莓派 / Debian ARM64 |
| **🐧 CentOS / Fedora 版** | `Gushen_v8.8.11_linux_x86_64.rpm` | CentOS Stream 9+ / Rocky / AlmaLinux 9+ / Fedora：`sudo dnf install ./Gushen_*.rpm` |
| **🐧 Linux 通用免安装版** | `Gushen_v8.8.11_linux_amd64.AppImage`<br>`Gushen_v8.8.11_linux_{x86_64,arm64}.tar.gz` | AppImage 单文件内置 GStreamer 媒体框架（赋予执行权限双击即用）及独立二进制压缩包 |
| **🍎 macOS** | `.dmg` (`aarch64` / `x64`) | 原生支持 Apple Silicon (M1–M4) 与 Intel Mac（首次打开可执行 `xattr -cr /Applications/古神.app`） |

---

## 古神核心技术天梯榜（28 项超融合硬核引擎）

古神摒弃了臃肿的 Electron 方案，采用 **100% 纯 Rust 核心（`siyecao-core`）+ Fascon 1.0 True-SoA 原生加速内核 + Tauri v2 极薄原生壳** 架构，并深度吸收融合了 Cloudflare Pingora、Linkerd、Tokio、Moka、QuickJS、FoldHash、SIMD UTF-8 等顶尖开源项目精髓，实现**秒级起播、独显零拷贝硬解、进度条零黑屏秒拖、万级弹幕零掉帧与全平台极低内存占用**。

### S+ 级：架构底座与流媒体核武器

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **1** | **Fascon 1.0 四核 True-SoA + `seq` 原生融合加速内核** | [Fascon 1.0](https://github.com/super-clutch/Fascon-programming-language) | 64 位桌面端静态内联链接 Fascon 1.0 生成的 C11 列式内核（零 `unsafe`、世代防 ABA、128B 缓存行对齐列式存储与 `POPCNT`/`TZCNT` 硬件位扫描）；实测 65,536 条弹幕固定谓词过滤列计数中位数仅 **227.7 ns**，较 Rust AoS 提速 **69.3×**。 |
| **2** | **Pingora Cut-Through 流式直通 HLS 引擎** | 灵感源自 [cloudflare/pingora](https://github.com/cloudflare/pingora) | 重构本地代理分片引擎为 `Mutex<Vec<Bytes>>` + `Body::from_stream` 边下边推直通流，**彻底消除等待分片 100% 下载完毕的阻塞**，首包 TTFB 降至 ~20ms，并结合共享 `Arc<[String]>` 窗口实现零拷贝预取。 |
| **3** | **Tauri v2 全平台单核原生架构** | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | Windows / macOS / Linux / Android 四端共享唯一 Rust 核心库 `siyecao-core`，调用系统原生 WebView 渲染，Windows 安装包仅 ~7.3 MiB，常驻内存远低于传统 Electron 客户端。 |
| **4** | **Linux 独显自动拓扑感知 + VA-API / DMA-BUF 零拷贝硬解** | Mesa / GStreamer `gst-plugin-va` / WebKitGTK | 启动自动扫描 `/sys/class/drm` 优选独立显卡（如 AMD Radeon RX 6600M），精准注入 `DRI_PRIME=pci-...` 与 `vah264dec`/`vah265dec`/`vavp9dec`/`vaav1dec` 优先级并屏蔽未连接副卡，配合 `HardwareAccelerationPolicy::Always` 常驻 DMA-BUF 零拷贝上屏，彻底杜绝双显卡跨 PCIe 回读与高刷微卡顿。 |
| **5** | **Tokio Work-Stealing 异步运行时 + Axum/Hyper 本地代理** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio)<br>[tokio-rs/axum](https://github.com/tokio-rs/axum) | 支撑数百影视站点并发聚合搜索、本地 HLS/MP4/磁力代理网关、独立网络进程 HTTP 封面加速与局域网手机遥控，高并发下 CPU 调度均匀、零线程饥饿。 |
| **6** | **librqbit 纯 Rust BitTorrent / 磁力边下边播引擎** | [ikatson/rqbit](https://github.com/ikatson/rqbit) | 原生集成 DHT / uTP / UPnP / 顺序流式下载能力（按需懒加载预热，冷启动零阻塞），支持磁力链接与 Torrent 直接在线秒播，纯 Rust TLS 无 OpenSSL 依赖。 |
| **7** | **Moka W-TinyLFU 并发缓存 + Singleflight 并发合并** | [moka-rs/moka](https://github.com/moka-rs/moka) | 基于 Java Caffeine 论文的 Rust 实现，用于封面图与 HLS 分片缓存；W-TinyLFU 淘汰策略显著提升热点命中率，`try_get_with` 自动合并重复并发请求，杜绝缓存击穿与回源风暴。 |
| **8** | **Wait-Free RCU `ArcSwap` 状态引擎 + 1ns 原子快旗** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 将全局状态读路径升级为无锁 RCU 快照，读操作零锁竞争、零克隆；高频开关镜像为 `AtomicBool`/`AtomicUsize`，读取延迟低至 ~1ns。 |
| **9** | **rquickjs 嵌入式 QuickJS 池化沙箱引擎** | [DelSkayn/rquickjs](https://github.com/DelSkayn/rquickjs) | 原生执行 Drpy2 动态源脚本，配套运行时对象池、`Arc<str>` 零克隆脚本缓存、`foldhash` 极速指纹、超时中断与内存上限熔断，彻底消除脚本冷启动卡顿与崩溃风险。 |

### S 级：Rust 极限性能与零拷贝黑科技

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **10** | **LLVM `opt-level = 3` + Fat LTO 自动向量化编译** | [rust-lang/rust](https://github.com/rust-lang/rust) | 发布配置开启满血 `opt-level = 3`、`lto = true`、`codegen-units = 1` 与 `strip = true`，允许 LLVM 跨 crate 深度内联与 SIMD 自动向量化，兼顾极限吞吐与精简体积。 |
| **11** | **Linkerd Peak-EWMA 峰值健康调度器** | 灵感源自 [linkerd/linkerd2-proxy](https://github.com/linkerd/linkerd2-proxy) | 针对站点响应延迟与失败率建立峰值指数加权移动平均模型：一旦遭遇超时或 >2× 延迟抖动立即快速降权，恢复期平滑回升，确保聚合搜索与播放线路始终优先命中健康高速源。 |
| **12** | **O(1) Epoch 预编译站点快照索引** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 通过 `(CONFIG_EPOCH, SITES_PREF_EPOCH, BLACKLIST_EPOCH)` 三元组校验维护 `ArcSwapOption<SitesSnapshot>`，将每次路由查询从反序列化 300+ 站点 JSON 降维至 O(1) 哈希索引查找。 |
| **13** | **FoldHash 超高速非加密哈希容器** | [orlp/foldhash](https://github.com/orlp/foldhash) | 封装 `FastMap` / `FastSet` / `FastDashMap` / `FastDashSet` 全面替换热路径默认 SipHash，大幅降低搜索聚合去重、站点路由、弹幕色彩映射与 EPG 频道匹配的 CPU 开销。 |
| **14** | **`simdutf8` SIMD UTF-8 校验 + `memchr` 零拷贝扫描** | [rusticstuff/simdutf8](https://github.com/rusticstuff/simdutf8)<br>[BurntSushi/memchr](https://github.com/BurntSushi/memchr) | 在 x86 (AVX2/SSE) 与 ARM (NEON) 上以向量指令加速 HTTP 响应体、弹幕 XML、EPG 节目表 UTF-8 校验与 BOM 定位，大幅缩短大体积文本解析耗时。 |
| **15** | **DNS Singleflight 合并 + `Arc<[SocketAddr]>` + SSRF 纵深防御** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 并发搜索与预热时合并同域名 DNS 查询消除 DNS 风暴；同时在解析结果层严格拦截私网/回环/链路本地/组播 IP 及重定向绕过，保障本地代理绝对安全。 |
| **16** | **Range Cache 多块连续零拷贝 206 合并流** | [tokio-rs/bytes](https://github.com/tokio-rs/bytes) | 针对大视频（MP4/MKV/网盘直链）的 Range 206 拖拽请求，单次流响应可利用 `Bytes::slice` 零拷贝连续拼接多达 8 个 1 MiB 缓存块，实现进度条丝滑秒拖。 |
| **17** | **独立网络进程 HTTP 封面加速通道 + 三级零拷贝缓存** | [tokio-rs/axum](https://github.com/tokio-rs/axum) + `Bytes` | 桌面端海报直通本地受令牌保护的 `/:token/cover` HTTP 通道，绕开 WebView 主线程自定义协议串行瓶颈，配合豆瓣真实封面自愈与确定性本地 SVG 兜底，分类海报秒开不丢图。 |
| **18** | **`tokio-util` `ReaderStream` + `spawn_blocking` 异步磁盘落盘** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 本地缓存播放采用 256 KiB `ReaderStream` 消除逐块堆分配；JSON 索引与封面缓存写入卸载至阻塞线程池，彻底杜绝 Tokio 工作线程磁盘 I/O 毛刺。 |
| **19** | **栈内联零堆分配套件（`compact_str` / `smallvec` / `itoa` / `ryu`）** | [ParkMyCar/compact_str](https://github.com/ParkMyCar/compact_str)<br>[servo/rust-smallvec](https://github.com/servo/rust-smallvec)<br>[dtolnay/itoa](https://github.com/dtolnay/itoa) / [dtolnay/ryu](https://github.com/dtolnay/ryu) | 将站点 Key、搜索词、EPG 频道别名、HTTP `Content-Length` 与浮点序列化全部留在栈上完成，显著减少堆分配次数与内存碎片。 |

### A+ 级：流式解析、数据结构与安全协议栈

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **20** | **`quick-xml` 流式状态机 + EPG `ETag` 304 零解析复用** | [tafia/quick-xml](https://github.com/tafia/quick-xml) | 彻底替代回溯正则解析 CMS XML 与 B 站弹幕/EPG，支持 `ETag`/`Last-Modified` 条件请求（304 零下载复用），万级弹幕与节目单毫秒级解析就绪。 |
| **21** | **`Aho-Corasick` 多模式自动机 + `DashMap` + `parking_lot`** | [BurntSushi/aho-corasick](https://github.com/BurntSushi/aho-corasick)<br>[xacrimon/dashmap](https://github.com/xacrimon/dashmap)<br>[Amanieu/parking_lot](https://github.com/Amanieu/parking_lot) | 一次线性扫描完成多关键词广告/敏感分类过滤；分片并发 Map 与轻量自适应锁全面替代标准库高开销锁。 |
| **22** | **纯 Rust `Reqwest` + `Rustls`（HTTP/2 + Brotli/Gzip）** | [seanmonstar/reqwest](https://github.com/seanmonstar/reqwest)<br>[rustls/rustls](https://github.com/rustls/rustls) | 全平台统一使用纯 Rust TLS 栈与 HTTP/2 多路复用，零系统 OpenSSL 依赖，完美兼容 Windows / macOS / Linux / Android 交叉编译。 |
| **23** | **Schwartzian O(N) 排序 + `Arc<[EpgProgram]>` 二分查找 + CSS 选择器池** | [causal-agent/scraper](https://github.com/causal-agent/scraper) | 搜索与选集合并采用 Schwartzian 变换避免重复计算；EPG 节目单支持 `partition_point` O(log N) 定位当前节目；HTML 解析内置 256 槽线程局部选择器缓存。 |
| **24** | **AES-128-CBC 离线解密 + WebDAV 加密同步 + 熔断式凭据保险箱** | [RustCrypto/block-ciphers](https://github.com/RustCrypto/block-ciphers)<br>[microsoft/windows-rs](https://github.com/microsoft/windows-rs) | 原生解密加密 HLS 流并自动合并；支持多端 WebDAV 加密备份与 LWW 增量合并；Token 与网盘 Cookie 存入系统级凭据库（Linux `secret-tool` 内置 800ms 超时熔断防锁死）。 |

### A 级：前端如丝般顺滑交互渲染引擎

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **25** | **进度条 GPU 帧冻结无缝跳转（`#seek-freeze-canvas` + `rVFC`）** | HTML5 `requestVideoFrameCallback` + 硬件快照 | 针对 MSE 跳转清空缓冲帧难题，在跳转前保持当前高清帧快照、遮挡下自动跨越 TS 首帧 PTS 微空洞，待新位置关键帧解码上屏后瞬时解冻，配合拖拽实时预览与单次提交，全程零黑屏闪烁。 |
| **26** | **全窗播放底层 DOM 挂起 + 高刷原生 VSync 弹幕引擎** | Canvas 2D 离屏精灵图 + Wayland/WebKit 合成优化 | 全窗播放自动挂起底层 `#app` 图层并空闲隐藏控制栏/空弹幕画布，让 `<video>` 零遮挡直通独显硬件层；弹幕预渲染为离屏精灵图并严格锁定 60Hz/100Hz/144Hz/165Hz 原生垂直同步。 |
| **27** | **直播 0ms 乐观秒切台 & Web Worker 独立解复用** | `hls.js` / `mpegts.js` Worker 管线 | 切换频道 0ms 乐观起播，后台并发测速优选最佳线路；全端开启 Web Worker 将 TS/FLV 解复用与解密完全移出 UI 主线程，按 `I` 键可实时查看渲染显卡、码率与掉帧率。 |
| **28** | **起播线路对冲预热 + 智能无滚动条滚轮/去重翻页** | 自研前端状态机 | 起播自动对次优线路发起 `proxyPrewarm` 对冲预热实现弱网秒切；大屏/超宽屏首屏无滚动条时支持滚轮向下直翻下一页，遇到源站重复页自动向后探测越过。 |
