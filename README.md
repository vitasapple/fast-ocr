# 大梨 OCR（DaLi OCR）

纯本地离线的桌面端 OCR 工具，支持 Windows 与 macOS。

**本项目完全免费开源（MIT License）。** 没有激活码、没有会员等级、没有机器码绑定、没有任何功能限制——表格还原、批量识别、PDF 多页识别、Word/PDF 导出、AI 助理全部开箱即用。

## 功能

- **图片 / 截图识别**：拖拽、粘贴、划屏截图，端侧毫秒级出字
- **表格识别**：几何拓扑还原合并单元格，导出 Excel / CSV / TSV / Markdown
- **PDF 多页识别**：整份文档一次解析并拼接
- **智能排版工作台**：断行接续、批量替换、正则清洗
- **智能文档**：Markdown 排版后导出 Word / PDF / 长图
- **大梨快传**：手机扫码直连电脑，局域网内拍照即传即识别
- **100% 离线**：图片与文本仅在本机处理，不进任何第三方服务器

## 技术栈

| 层 | 实现 |
| :--- | :--- |
| 桌面壳 | Tauri 2 + Rust（内置 `tiny_http` 本地静态服务） |
| OCR 推理 | PaddleOCR.js（PP-OCRv5 / PP-OCRv6）+ ONNX Runtime Web（WASM / WebGPU） |
| 表格重构 | OpenCV.js 直线检测 + 几何投影 + HTML Table 还原 |
| 前端 | 原生 HTML / CSS / ES Module，无框架依赖 |

所有 `.wasm`、模型与第三方前端资源均已内置在 `src/`，运行时不请求外网 CDN。

## 开发

```bash
npm install          # 安装 Tauri CLI
npm run dev          # 启动开发模式

./dev-mac.sh         # macOS
dev-windows.bat      # Windows
```

## 构建

```bash
npm run build:mac:arm64      # macOS Apple Silicon
npm run build:mac:x64        # macOS Intel
npm run build:win            # Windows (NSIS 安装包)
```

或直接使用脚本：`./build-mac.sh`、`build-windows.bat`。

推送 `main` 分支或 `v*` 标签会触发 GitHub Actions 自动构建三端安装包并发布到 Releases。

## 目录结构

```text
src/                 前端页面与内置资源
  index.html         主界面（识别 / 表格 / 排版 / 文档 / 历史 / 设置）
  pdf.html           PDF 识别页
  mobile.html        手机端快传页
  editor/            内嵌 Markdown 编辑器
  models/            离线 OCR 模型
  npm2/ vendor/      ONNX Runtime、OpenCV、PDF.js、二维码等本地资源
src-tauri/           Rust 桌面壳与打包配置
worker/              Cloudflare Worker（更新检查 / 公告 / 反馈）
server.py            局域网快传服务（Python 备选实现）
```

## 许可

MIT License。欢迎 Issue 与 PR。
