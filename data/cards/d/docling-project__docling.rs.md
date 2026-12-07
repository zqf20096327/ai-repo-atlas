# docling-project/docling.rs

⭐ 171 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**用 Rust 将 PDF/Office/音视频等文档转为 Markdown 与 RAG 可用格式**

IBM docling 的 Rust 移植，以单个静态二进制把 PDF、Office、HTML、扫描件、音频/视频转换为 Markdown、docling JSON、RAG chunks 等输出，内置布局分析、TableFormer 与 OCR（ONNX 模型，小于 1 GB）。提供 CLI、Python/Node/Rust 绑定、C ABI、HTTP 服务、wasm 浏览器版与 MCP 服务器；提供 MarkItDown/Marker/MinerU 的替换式导入路径。crate 之间要求完全相同的版本号，需一起升级。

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

- PDF、Office、HTML、扫描件、音视频转 Markdown/JSON/chunks，输出与 Python docling 逐字节一致
- 单静态二进制，无 Python 与 PyTorch；提供 MarkItDown、Marker、MinerU 的替换式导入
- 提供 CLI、HTTP 服务、MCP 服务器、wasm 浏览器版及 Rust/Python/Node/C/C#/Go/Java/Swift 绑定
- 附带 docling-rag 子系统：chunk、embed 与检索的 REST API 及 Web UI

## 适用场景

- 把文档库批量转换为 RAG 管线可读取的 chunks
- 在无 Python 环境下通过 CLI 或 HTTP 服务做文档解析
- 通过 MCP 让 Claude Desktop/Cursor 等客户端读取本地文档
- 浏览器本地端（wasm）转换文档且数据不出设备

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L121: - **From Python docling:** `from docling_rs import DocumentConverter`;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8049410e6e78` · [字段定义](../../DATASET.md)*
