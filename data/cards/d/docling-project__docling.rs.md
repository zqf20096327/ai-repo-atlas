# docling-project/docling.rs

⭐ 201 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**为 LLM/RAG 管线把 PDF 等文档转成 Markdown 的 Rust 引擎**

IBM docling 的 Rust 移植，将 PDF、Office、HTML、扫描件、音视频转换为 Markdown、docling JSON、HTML、LaTeX、RAG chunks 等格式，保持标题、表格结构与 OCR 结果。以单一静态二进制分发，无 Python/PyTorch 依赖，内置布局分析、TableFormer、OCR、Whisper 等 ONNX 模型。提供 CLI、Rust/Python/Node/wasm/HTTP 多语言接口，以及与 LangChain、AutoGen、Microsoft Agent Framework、MCP 的集成和可插拔后端机制。各 crates 需严格同版本升级。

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

- 单一二进制内运行布局分析、TableFormer、OCR 与 Whisper 等 ONNX 模型
- 兼容 MarkItDown、Marker、MinerU 的导入迁移路径与 API
- 多形态入口：CLI、Python/Node/Rust 库、浏览器 wasm、HTTP server、MCP server
- 提供 docling-rag 子系统：监视文件夹与 Google Drive 的索引与引用式问答

## 适用场景

- 批量把 PDF/Office 文档转成 Markdown 供 RAG 管线使用
- 通过 MCP 让 Claude Desktop/Cursor 等 agent 读取文档
- 在浏览器端本地完成文档转换（wasm）
- 为 LangChain/AutoGen 的记忆或向量库填充带页码的文档 chunks

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L121: - **From Python docling:** `from docling_rs import DocumentConverter`;

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 148 --> 203
    line [152, 155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194, 195, 199, 199]
```

2026-11-27 152 → 2026-12-26 199（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a3b29adf6159` · [字段定义](../../DATASET.md)*
