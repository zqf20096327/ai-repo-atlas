# docling-project/docling.rs

⭐ 199 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**文档转换引擎 Rust 移植：把 PDF/Office/音视频转成 LLM 可读格式**

IBM docling 的 Rust 移植，用单个静态二进制将 PDF、Office、HTML、扫描件、音频视频等转换为 Markdown、docling JSON、RAG chunks 等输出，保留标题结构、表格与 OCR 识别，无需 Python/PyTorch。提供 CLI、Rust/Python/JS 库、HTTP 服务与 wasm 浏览器版；为 MarkItDown、Marker、MinerU 提供换导入即可迁移的兼容 API 层，并内置 MCP server 与 LangChain/AutoGen/Agent Framework 集成。模型文件（layout/OCR/TableFormer/Whisper，<1GB）需单独下载；ffmpeg 仅视频抽帧时需要。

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

- 单一静态二进制覆盖 PDF 版面分析、表格识别（TableFormer）与 OCR
- 兼容 MarkItDown/Marker/MinerU 的 API，换导入即可迁移
- 多语言接入：Rust、Python、Node/Bun、wasm、C header 及 HTTP 服务
- 内置 MCP server，可接入 Claude Desktop/Cursor/VS Code

## 适用场景

- 把文档库批量转成 Markdown/JSON 供 RAG 管线使用
- 在无 Python 环境的机器上做 PDF OCR 与表格提取
- 给 Claude Desktop 等 agent 配一个文档转换 MCP 工具
- 浏览器本地（wasm）转换文档，数据不出设备

## 场景标签

`文档解析` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L25: match. docling.rs runs the same models from a single binary: PDF 4.3× faster

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 144 --> 199
    line [148, 149, 152, 155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194, 195]
```

2026-11-25 148 → 2026-12-24 195（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e591be61c75a` · [字段定义](../../DATASET.md)*
