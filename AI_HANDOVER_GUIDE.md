# 大梨 OCR（DaLi OCR）项目架构与交接指南

> **文档性质**：面向接棒开发者 / AI 助手的全景技术交接文档。
> **项目定位**：免费开源的本地离线 OCR 桌面客户端（MIT License），无会员、无激活码、无机器码校验、无功能限制。

---

## 目录

1. [项目概况](#一项目概况)
2. [技术架构与系统原理](#二技术架构与系统原理)
3. [功能全景](#三功能全景)
4. [开源与授权模型](#四开源与授权模型)
5. [跨平台构建与发布流水线](#五跨平台构建与发布流水线)
6. [品牌资产与视觉规范](#六品牌资产与视觉规范)
7. [开发约定与注意事项](#七开发约定与注意事项)
8. [代码仓库关键文件速查表](#八代码仓库关键文件速查表)

---

## 一、项目概况

### 1.1 产品基本信息

* **产品名称**：大梨 OCR（英文代号：DaLi OCR / fast-ocr）
* **产品形态**：Tauri 2 桌面客户端（Windows 10/11、macOS Apple Silicon、macOS Intel）
* **许可协议**：MIT License，完全免费开源
* **核心主张**：
  * 纯离线端侧高精度 OCR，敏感数据绝不上云。
  * 复杂表格无损还原，一键直出 Excel。
  * 手机扫码直连电脑，局域网极速传图。

### 1.2 与商业 OCR 的差异

* **对比云端 OCR**：不按次计费、不强制联网、不上传任何图片或文本；断网可用。
* **对比通用开源工具**：开箱即用，无需 Python / CUDA 环境；表格合并单元格可还原；自带手机跨屏快传。

---

## 二、技术架构与系统原理

### 2.1 整体架构拓扑

```text
┌─────────────────────────────────────────────────────────────────┐
│                       大梨 OCR 桌面客户端                         │
│                                                                 │
│  ┌─────────────────────────┐       ┌─────────────────────────┐  │
│  │   Tauri / Rust 后端     │       │   Web 前端 (UI & AI)     │  │
│  │                         │       │                         │  │
│  │ • 本地轻量 HTTP Server   │◄─────►│ • PaddleOCR.js 端侧推理  │  │
│  │   (tiny_http)           │  IPC  │ • ONNXRuntime-Web (WASM)│  │
│  │ • 局域网物理 IP 探测     │       │ • OpenCV.js 几何拓扑分析 │  │
│  │ • 原生文件系统读写      │       │ • 方案 A 表格 Excel 导出 │  │
│  │ • 系统截图交互          │       │                         │  │
│  └────────────┬────────────┘       └─────────────────────────┘  │
└───────────────┼─────────────────────────────────────────────────┘
                │ WiFi 局域网传输
                ▼
┌──────────────────────────────────┐
│      手机端 (iOS / Android)       │
│ • 无需安装 App，浏览器扫码即用      │
│ • 拍照或相册选图直传电脑端         │
└──────────────────────────────────┘
```

### 2.2 关键技术实现原理

#### 1. 前端端侧 AI 推理引擎（PaddleOCR.js + ONNX Runtime）

* **技术方案**：基于 PP-OCRv5 / PP-OCRv6 轻量化模型（Det 文本检测 + Rec 文本识别），转换为 ONNX 格式。
* **运行环境**：`onnxruntime-web` + WebAssembly（SIMD / 多线程）+ WebGPU，在 WebView 内直接使用本地 CPU / GPU 算力。
* **完全本地化**：所有 `.wasm`、OpenCV.js、模型与字体字典均内置在 `src/npm2`、`src/vendor`、`src/models`，启动时不请求任何外网 CDN。

#### 2. 「大梨快传」局域网直连（Rust `tiny_http`）

* `src-tauri/src/main.rs` 启动轻量 HTTP 服务（默认端口 8000，冲突时自动探测空闲端口）。
* **物理网卡探测**：`is_valid_physical_lan_ip()` 过滤 Docker、VPN、虚拟网卡与回环地址（排除 `127.*`、`198.18.*`、`100.*` 等），提取真实内网 IP。
* **交互流程**：
  1. 电脑端按内网 IP 生成二维码。
  2. 手机扫码打开内网上传页（`src/mobile.html`）。
  3. 手机选图或拍照，图片流经 HTTP POST 进入电脑内存。
  4. 电脑端通过 Tauri 事件推送触发端侧 OCR。
  5. 全程不出局域网，不产生云端带宽成本。

#### 3. 方案 A：高保真复杂表格空间重构

1. 使用 OpenCV.js 提取水平线、垂直线及交点。
2. 将文本包围盒与网格交叉点做二维平面投影。
3. 计算相邻行高、列宽，识别跨行（rowspan）与跨列（colspan）合并。
4. 生成标准 HTML Table，并通过 SheetJS / xlsx 导出原生 `.xlsx`。

---

## 三、功能全景

| 功能模块 | 说明 |
| :--- | :--- |
| **截图 / 单图识别** | 快捷键划屏截图、剪贴板粘贴、拖拽导入，毫秒级输出文本 |
| **方案 A 表格识别** | 合并单元格还原，导出 Excel / CSV / TSV / Markdown / HTML |
| **大梨快传（跨屏）** | 手机扫码直连电脑，照片拍立得即传即转 |
| **批量 / 长图识别** | 多图队列处理、长文档解析 |
| **PDF 多页识别** | 整份 PDF 逐页渲染后批量识别并拼接 |
| **智能排版工作台** | 断行接续、批量替换、正则清洗、中英混排处理 |
| **智能文档** | Markdown 渲染后导出 Word / PDF / 长图 |
| **历史记录** | 本地 IndexedDB 缓存，支持多格式导出 |
| **AI 智能助理** | 校对、翻译、摘要、票据结构化提取 |

> 所有功能对全部用户开放，不存在按功能的付费门槛。

---

## 四、开源与授权模型

* **许可证**：MIT License。
* **客户端**：无激活码、无机器码指纹、无会员等级、无试用期、无设备绑定、无功能拦截。
* **历史数据清理**：`src/index.html` 的 `clearLegacyLicenseStorage()` 会清除旧版本写入的 `dali_license_*`、`dali_lic_v3`、`dali_lic_v2`、`dali_machine_*` 等键，避免升级后残留。
* **保留的远程接口**：`worker/` 中的更新检查（`/update`）、公告（`/notice`）、反馈（`/feedback`）与开发者看板；均为可选能力，缺失时客户端静默降级，不影响离线识别。
* **兼容垫片**：`isProActivated()` 恒返回 `true`、`showProFeatureModal()` 直接执行回调，用于兼容历史调用点与内嵌编辑器，请勿再新增依赖它们的门控逻辑。

---

## 五、跨平台构建与发布流水线

基于 **GitHub Actions**（`.github/workflows/build.yml`）：

* **触发条件**：推送 `main`、推送 `v*` 标签、或手动 `workflow_dispatch`。
* **并行构建**：
  1. `windows-latest` → NSIS 安装包 `.exe`
  2. `macos-latest` + `aarch64-apple-darwin` → `.dmg` / `.app`
  3. `macos-latest` + `x86_64-apple-darwin` → `.dmg` / `.app`
* **打包前资源校验**：发布前会检查 `index.html`、`pdf.html`、`mobile.html`、`editor/`、`vendor/`、`npm2/` 关键运行时以及 6 个 OCR 模型是否齐全，缺失即中止，避免产出不可用的安装包。
* **发布**：产物汇总后由 `softprops/action-gh-release` 发布到 `https://github.com/vitasapple/fast-ocr/releases`。
* **版本号唯一来源**：`src-tauri/tauri.conf.json` 的 `version`。升级版本时需同步 `package.json`、`src-tauri/Cargo.toml`、`src-tauri/Cargo.lock` 与 `src/index.html` 的 `APP_VERSION`。

---

## 六、品牌资产与视觉规范

* **图标**：眨眼微笑的大梨吉祥物，浅奶黄圆角卡片底色 `#FEFFF1`，符合 macOS Squircle 规范。
* **主要色调**：
  * 主品牌黄：`#FDD92B` / `#F59E0B`
  * 背景浅奶黄：`#FEFFF1` / `#FEFCE8`
  * 文本深黑灰：`#1E293B`
  * 强调绿：`#10B981`
* **图标资源**：
  * 母图：`src-tauri/icons/logo_master.png`（1024×1024）
  * macOS：`src-tauri/icons/icon.icns`
  * Windows：`src-tauri/icons/icon.ico`
  * 网页：`src/logo.png`、`src/favicon.ico`

---

## 七、开发约定与注意事项

1. **功能诚实性**：不要宣称手写草书 100% 无差错；识别结果仍需人工核对。
2. **离线优先**：任何新功能都不得引入必需的外网依赖；确需联网的能力必须可降级。
3. **技术栈认知**：本项目是 Tauri（Rust）+ Web 技术栈，不是 Electron，也不是 Python GUI。
4. **不要复活付费体系**：新增代码不应引入激活码、设备绑定、会员等级或功能拦截。
5. **模型与运行时体积较大**：`src/models`、`src/npm2`、`src/vendor` 均为必需资源，注意 `.gitignore` 与打包 `resources` 配置保持一致。
6. **修改 UI 后自检**：`src/index.html` 是单文件大页面，改动后请用 `node --check` 校验提取出的 module 脚本，并在浏览器中实际跑一遍主流程（识别 → 表格 → 排版 → 文档导出）。

---

## 八、代码仓库关键文件速查表

| 文件相对路径 | 作用与核心职责 |
| :--- | :--- |
| `src-tauri/src/main.rs` | Tauri Rust 后端：`tiny_http` 本地服务、物理 IP 探测、原生截图、资源目录解析 |
| `src/index.html` | 主界面单页：PaddleOCR 推理、方案 A 表格拓扑、排版工作台、文档导出、历史记录 |
| `src/pdf.html` | PDF 多页识别页 |
| `src/mobile.html` | 手机端局域网快传页 |
| `src/editor/` | 内嵌 Markdown 编辑器与 i18n |
| `src/models/` | 离线 OCR 模型（PP-OCRv5 / v6，6 个 `.tar`） |
| `src/npm2/` | 本地 ONNX Runtime Web 与 PaddleOCR.js 运行时 |
| `src/vendor/` | OpenCV.js、PDF.js、二维码等本地依赖 |
| `src-tauri/tauri.conf.json` | Tauri 配置：版本号、窗口、打包目标与 `resources` 映射 |
| `.github/workflows/build.yml` | 三端自动构建、资源校验与 Release 发布 |
| `worker/index.js` | Cloudflare Worker：更新检查、公告、反馈看板 |
| `server.py` | 局域网快传的 Python 备选服务实现 |
| `src-tauri/icons/` | 全套应用图标 |

---

*文档随代码演进，改动架构时请同步更新。* 🍐
