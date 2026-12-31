# docling-project/docling.rs

⭐ 205 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**Rust 实现的文档解析库：为 LLM/RAG 管线转换文档**

Python docling 的 Rust 移植，把 PDF、Office、HTML、扫描件、音视频等文档转换为 Markdown、docling JSON 等格式。核心机制是用单个静态二进制运行 docling 的布局分析、TableFormer 与 OCR 模型（ONNX，含 Whisper），无需 Python 与 PyTorch。提供 CLI、HTTP 服务器、MCP server，以及 Rust/Python/Node/浏览器 wasm 等多语言接口，并兼容 MarkItDown、Marker、MinerU 的 API；PDF/图片/音频转换需先下载模型（小于 1 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制运行布局分析、TableFormer、OCR、Whisper 等 ONNX 模型，无 Python/PyTorch 依赖
- 提供 docling-serve 兼容服务器与 MCP server（docling-rs mcp）
- 兼容 MarkItDown、Marker、MinerU 4 的 API，换 import 即可迁移
- 多语言接入：Rust、Python、Node.js/Bun、wasm 浏览器端、C/C++/C#/Go/Java/Swift（C header）

## 适用场景

- 把文档批量转换为 Markdown/JSON 喂给 RAG 管线
- 为 Claude Desktop、Cursor 等 MCP 客户端提供文档转换工具
- 通过 docling-serve 兼容服务器接入 Open WebUI、n8n、Dify
- 在浏览器本地转换文档（wasm，数据不出设备）

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L26: recognition and OCR. docling has the models for that, and a Python stack to

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 150 --> 210
    line [155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194, 195, 199, 201, 205]
```

2026-12-01 155 → 2026-12-31 205（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `15fc9682fb1c` · [字段定义](../../DATASET.md)*
