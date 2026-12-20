# docling-project/docling.rs

⭐ 194 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**给 RAG/LLM 管线的 Rust 文档转换工具：PDF/Office/音频转 Markdown**

Python docling 的 Rust 移植，从单个静态二进制将 PDF、Office、HTML、扫描件、音视频等文档转换为 Markdown、docling JSON、文本、LaTeX、RAG chunks 等格式，输出与 Python docling 字节级一致，无 Python/PyTorch 依赖。提供 CLI、HTTP 服务、Rust/Python/Node/wasm/C FFI 等多语言接口，并内置 MCP 服务器与 LangChain/AutoGen/Microsoft Agent Framework 集成。PDF/图像/音频转换需下载 ONNX 模型（布局、OCR、TableFormer、Whisper，合计不到 1 GB）；视频帧采样为可选功能，依赖系统 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制，支持 Linux x64/arm64/s390x、macOS、Windows 预编译与 wasm 浏览器端运行
- 内置 MCP 服务器（docling-rs mcp），可接入 Claude Desktop、Claude Code、Cursor、VS Code
- 兼容 MarkItDown、Marker、MinerU 的导入 API，换 import 即迁移
- 提供 docling-serve 兼容服务器，Open WebUI/n8n/Dify/LangChain 客户端可直接对接

## 适用场景

- 为 RAG 管线批量转换企业文档库为分块文本
- 通过 MCP 让编码助手直接读取本地 PDF/Office 文档
- 在浏览器本地（wasm）离线转换文档，数据不出设备
- 替换 Python docling 部署，改用单二进制或容器服务

## 场景标签

`RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L135: - **A drop-in server for docling-serve:** Open WebUI uses it as its Docling
> L144: - **LangChain:** `pip install "docling-rs[langchain]"` — langchain-docling's

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 137 --> 199
    line [142, 143, 145, 148, 149, 152, 155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194]
```

2026-11-21 142 → 2026-12-20 194（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `029a403e9cf0` · [字段定义](../../DATASET.md)*
