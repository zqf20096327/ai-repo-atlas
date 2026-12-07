# docling-project/docling.rs

⭐ 171 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**Rust 重写的文档转换器：把 PDF/Office/音频转为 LLM/RAG 可读格式**

IBM docling 的 Rust 移植，以单个静态二进制把 PDF、Office、HTML、扫描件、音视频转换为 Markdown、docling JSON、RAG chunks 等输出，内置布局分析、表格识别与 OCR（ONNX 模型，低于 1GB，无需 Python/PyTorch）。提供 CLI、Rust/Python/Node 绑定、wasm 浏览器版、兼容 docling-serve 的 HTTP 服务器、MCP 服务器，以及面向 LangChain/AutoGen/Microsoft Agent Framework 的加载器扩展；另附 docling-rag 子系统（REST API + Web UI）。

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

- 单二进制转换 PDF/Office/HTML/扫描件/音视频，无需 Python 与 PyTorch
- 兼容 MarkItDown/Marker/MinerU 的 API，可换 import 迁移
- MCP 服务器供 Claude Desktop/Cursor 等调用 convert 工具
- 面向 LangChain、AutoGen、Microsoft Agent Framework 的 pip 扩展

## 适用场景

- 为 RAG 管线批量把文档转为 Markdown/chunks
- 本地浏览器内（wasm）转换文档且不上传数据
- 通过 docling-serve 兼容接口接入 Open WebUI、n8n、Dify
- 给 Agent 框架提供文档读取与索引工具

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L129:  Typst… through pandoc), WebVTT subtitles, RAG chunks and page images
> L140: - **AI agents (MCP):** `docling-rs mcp` gives Claude Desktop, Claude Code,
> L159: - **RAG:** `docling-rag` — chunk, embed and search with a REST API and a web

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 105 --> 177
    line [111, 132, 133, 135, 137, 138, 141, 142, 143, 145, 148, 149, 152, 155, 156, 157, 162, 169, 171, 171]
```

2026-11-07 111 → 2026-12-07 171（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `07007afc67e1` · [字段定义](../../DATASET.md)*
