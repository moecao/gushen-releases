# 古神 (Gushen) — 极致性能跨平台影视聚合客户端

> **官方发布仓库**（本仓库仅提供全平台正式安装包下载，不含源代码）。  
> 当前最新版本：**v8.8.8**（Rust 核心 20 项超融合提速引擎全面落地）。

请前往右侧 **[Releases](https://github.com/moecao/gushen-releases/releases/latest)** 下载对应系统的最新安装包：

| 平台 | 安装包格式 | 说明 |
| :--- | :--- | :--- |
| **Windows** | `.exe` (NSIS) | x64 一键安装，内置 WebView2 轻量化运行 |
| **macOS** | `.dmg` | 原生支持 Apple Silicon (`aarch64`) 与 Intel (`x64`) |
| **Android / 鸿蒙 HarmonyOS** | `.apk` | 提供 `arm64-v8a` / `armeabi-v7a` / `x86_64` 多架构包 |
| **Linux / ChromeOS** | `.AppImage` / `.deb` / `.pkg.tar.zst` / `.tar.gz` | AppImage 内置完整 GStreamer 媒体框架 |

---

## 古神核心技术天梯榜（按硬核程度与性能含金量排列）

古神摒弃了臃肿的 Electron 方案，采用 **100% 纯 Rust 核心（`siyecao-core`）+ Tauri v2 原生壳** 架构，并深度吸收融合了 Cloudflare Pingora、Linkerd、Tokio、Moka、QuickJS、FoldHash、SIMD UTF-8 等 GitHub 顶尖开源项目精髓，实现**秒级起播、万级弹幕零掉帧、全平台极低内存占用**。

### S+ 级：架构底座与流媒体核武器

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **1** | **Pingora Cut-Through 流式直通 HLS 引擎** | 灵感源自 [cloudflare/pingora](https://github.com/cloudflare/pingora) | 重构本地代理分片引擎为 `Mutex<Vec<Bytes>>` + `Body::from_stream` 边下边推直通流，**彻底消除等待分片 100% 下载完毕的阻塞**，首包 TTFB 降至 ~20ms，并结合共享 `Arc<[String]>` 窗口实现零拷贝预取。 |
| **2** | **Tauri v2 全平台单核原生架构** | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | Windows / macOS / Linux / Android 四端共享唯一 Rust 核心库 `siyecao-core`，调用系统原生 WebView 渲染，Windows 安装包仅 ~7 MiB，常驻内存远低于传统 Electron 客户端。 |
| **3** | **Tokio Work-Stealing 异步运行时 + Axum/Hyper 本地代理** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio)<br>[tokio-rs/axum](https://github.com/tokio-rs/axum) | 支撑数百影视站点并发聚合搜索、本地 HLS/MP4/磁力代理网关、离线缓存与局域网手机遥控，高并发下 CPU 调度均匀、零线程饥饿。 |
| **4** | **librqbit 纯 Rust BitTorrent / 磁力边下边播引擎** | [ikatson/rqbit](https://github.com/ikatson/rqbit) | 原生集成 DHT / uTP / UPnP / 顺序流式下载能力，支持磁力链接与 Torrent 直接在线秒播与拖拽，无需安装任何第三方下载器，且采用纯 Rust TLS 无 OpenSSL 依赖。 |
| **5** | **Moka W-TinyLFU 并发缓存 + Singleflight 并发合并** | [moka-rs/moka](https://github.com/moka-rs/moka) | 基于 Java Caffeine 论文的 Rust 实现，用于 96 MiB 封面图与 HLS 分片缓存；W-TinyLFU 淘汰策略显著提升热点命中率，`try_get_with` 自动合并重复并发请求，杜绝缓存击穿与重复回源风暴。 |
| **6** | **Wait-Free RCU `ArcSwap` 状态引擎 + 1ns 原子快旗** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 将全局状态读路径从互斥锁升级为无锁 RCU（Read-Copy-Update）快照，读操作零锁竞争、零克隆；同时将高频开关（去广告、并发度、完整源、内置直播）镜像为 `AtomicBool`/`AtomicUsize`，读取延迟低至 ~1ns。 |
| **7** | **rquickjs 嵌入式 QuickJS 池化沙箱引擎** | [DelSkayn/rquickjs](https://github.com/DelSkayn/rquickjs) | 原生执行 Drpy2 动态源脚本，配套运行时对象池、`Arc<str>` 零克隆脚本缓存、`foldhash` 极速预处理指纹、超时中断与内存上限熔断，彻底消除脚本冷启动卡顿与异常崩溃风险。 |

### S 级：Rust 极限性能与零拷贝黑科技

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **8** | **LLVM `opt-level = 3` + Fat LTO 自动向量化编译** | [rust-lang/rust](https://github.com/rust-lang/rust) | 发布配置开启满血 `opt-level = 3`、`lto = true`、`codegen-units = 1` 与 `strip = true`，允许 LLVM 跨 crate 深度内联与 SIMD 自动向量化，在压榨极限吞吐的同时保持精简体积。 |
| **9** | **Linkerd Peak-EWMA 峰值健康调度器** | 灵感源自 [linkerd/linkerd2-proxy](https://github.com/linkerd/linkerd2-proxy) | 针对站点响应延迟与失败率建立峰值指数加权移动平均模型：一旦遭遇超时或 >2× 延迟抖动立即快速降权，恢复期平滑回升，确保聚合搜索与播放线路始终优先命中健康高速源。 |
| **10** | **O(1) Epoch 预编译站点快照索引** | [vorner/arc-swap](https://github.com/vorner/arc-swap) | 通过 `(CONFIG_EPOCH, SITES_PREF_EPOCH, BLACKLIST_EPOCH)` 三元组校验维护 `ArcSwapOption<SitesSnapshot>`，将每次路由查询从“反序列化 300+ 站点 JSON”降维至 O(1) 哈希索引查找。 |
| **11** | **FoldHash 超高速非加密哈希容器** | [orlp/foldhash](https://github.com/orlp/foldhash) | 封装 `FastMap` / `FastSet` / `FastDashMap` / `FastDashSet` 全面替换热路径默认 SipHash，大幅降低搜索聚合去重、站点路由、弹幕色彩映射与 EPG 频道匹配的 CPU 开销。 |
| **12** | **`simdutf8` SIMD UTF-8 校验 + `memchr` 零拷贝扫描** | [rusticstuff/simdutf8](https://github.com/rusticstuff/simdutf8)<br>[BurntSushi/memchr](https://github.com/BurntSushi/memchr) | 在 x86 (AVX2/SSE) 与 ARM (NEON) 上以向量指令加速 HTTP 响应体、弹幕 XML、EPG 节目表 UTF-8 校验与 BOM 定位，大幅缩短大体积文本解析耗时。 |
| **13** | **DNS Singleflight 合并 + `Arc<[SocketAddr]>` + SSRF 纵深防御** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 并发搜索与预热时合并同域名 DNS 查询消除 DNS 风暴；同时在解析结果层严格拦截私网/回环/链路本地/组播 IP 及重定向绕过，保障本地代理绝对安全。 |
| **14** | **Range Cache 多块连续零拷贝 206 合并流** | [tokio-rs/bytes](https://github.com/tokio-rs/bytes) | 针对大视频（MP4/MKV/网盘直链）的 Range 206 拖拽请求，单次流响应可利用 `Bytes::slice` 零拷贝连续拼接多达 8 个 1 MiB 缓存块，实现进度条丝滑秒拖。 |
| **15** | **`tokio-util` `ReaderStream` + 512 KiB `BufWriter` 异步磁盘 I/O** | [tokio-rs/tokio](https://github.com/tokio-rs/tokio) | 本地缓存播放采用 256 KiB `ReaderStream` 消除逐块堆分配；离线缓存下载采用 512 KiB `BufWriter` 与 250ms 节流锁同步，大幅降低磁盘 syscall 次数与锁竞争。 |
| **16** | **栈内联零堆分配套件（`compact_str` / `smallvec` / `itoa` / `ryu`）** | [ParkMyCar/compact_str](https://github.com/ParkMyCar/compact_str)<br>[servo/rust-smallvec](https://github.com/servo/rust-smallvec)<br>[dtolnay/itoa](https://github.com/dtolnay/itoa) / [dtolnay/ryu](https://github.com/dtolnay/ryu) | 将站点 Key、搜索词、EPG 频道别名、HTTP `Content-Length` 与浮点序列化全部留在栈上完成，显著减少堆分配次数与内存碎片。 |

### A+ 级：流式解析、数据结构与安全协议栈

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **17** | **`quick-xml` 流式状态机 + DOD 扁平弹幕引擎** | [tafia/quick-xml](https://github.com/tafia/quick-xml) | 彻底替代回溯正则解析 CMS XML 与 B 站弹幕/EPG，配合深度防护、GBK 解码、DOD 扁平结构体、`sort_unstable_by` 与双路并发 `tokio::join!` CID 探测，万级弹幕毫秒级解析就绪。 |
| **18** | **`Aho-Corasick` 多模式自动机 + `DashMap` + `parking_lot`** | [BurntSushi/aho-corasick](https://github.com/BurntSushi/aho-corasick)<br>[xacrimon/dashmap](https://github.com/xacrimon/dashmap)<br>[Amanieu/parking_lot](https://github.com/Amanieu/parking_lot) | 一次线性扫描完成多关键词广告/敏感分类过滤；分片并发 Map 与轻量自适应锁全面替代标准库高开销锁。 |
| **19** | **纯 Rust `Reqwest` + `Rustls`（HTTP/2 + Brotli/Gzip）** | [seanmonstar/reqwest](https://github.com/seanmonstar/reqwest)<br>[rustls/rustls](https://github.com/rustls/rustls) | 全平台统一使用纯 Rust TLS 栈与 HTTP/2 多路复用，零系统 OpenSSL 依赖，完美兼容 Windows / macOS / Linux / Android 交叉编译。 |
| **20** | **Schwartzian O(N) 排序 + `Arc<[EpgProgram]>` 二分查找 + 线程局部 CSS 选择器池** | [causal-agent/scraper](https://github.com/causal-agent/scraper) | 搜索与选集合并采用 Schwartzian 变换避免排序比较器重复计算；EPG 节目单共享 `Arc` 切片并支持 `partition_point` O(log N) 定位当前节目；HTML 解析内置 256 槽线程局部选择器缓存避免重复编译。 |
| **21** | **AES-128-CBC 离线解密 + WebDAV 加密增量同步 + 系统凭据保险箱** | [RustCrypto/block-ciphers](https://github.com/RustCrypto/block-ciphers)<br>[microsoft/windows-rs](https://github.com/microsoft/windows-rs) | 原生解密加密 HLS 流并自动合并为标准视频文件；支持多端 WebDAV 加密备份与 LWW 增量合并；Token 与网盘 Cookie 存入系统级凭据库避免明文落盘。 |

### A 级：前端如丝般顺滑交互渲染引擎

| 排名 | 核心技术 | 技术来源 | 对古神的贡献与作用 |
| :---: | :--- | :--- | :--- |
| **22** | **直播 0ms 乐观秒切台 & 140ms 批量探活渲染** | 自研前端状态机 | 切换频道立即触发播放无需等待探活完成，后台并发测速自动优选最佳线路，探活进度 140ms 合批更新 DOM，收藏/隐藏本地 0ms 瞬时生效。 |
| **23** | **弹幕离屏 Canvas 精灵图缓存 + O(log N) 二分 Seek** | Canvas 2D 离屏合成架构 | 弹幕文字预渲染为离屏精灵图，每帧通过 `drawImage` GPU 加速合成，结合无碰撞轨道分配、二分查找进度定位与暂停零重绘，密集弹幕稳定 60fps+。 |
| **24** | **起播线路对冲预热 + 进度条脏值 Diff + `content-visibility: auto`** | Chromium / WebKit 现代渲染管线 | 起播自动对次优线路发起 `proxyPrewarm` 对冲预热实现弱网秒切；进度条视觉更新做脏值比对；海报网格启用 `content-visibility: auto` 离屏剔除与单 rAF 封面批量测量，千级列表滑动零掉帧。 |
