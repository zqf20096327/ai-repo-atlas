# docling-project/docling.rs

⭐ 193 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**文档转 Markdown/JSON 的 Rust 引擎，供 LLM 与 RAG 使用**

IBM docling 的 Rust 移植：单个静态二进制将 PDF、Office、HTML、扫描件、音视频转换为 Markdown、docling JSON、RAG chunks 等输出，内置布局分析、TableFormer 与 OCR 的 ONNX 模型（合计不足 1 GB），无 Python/PyTorch 依赖。提供 CLI、Rust/Python/Node/C 等多语言绑定、HTTP 服务、wasm 浏览器版与 MCP server；PDF/Office/HTML 转换是 Python 版的直接移植，输出 byte-for-byte 一致。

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

- 单二进制运行 docling 同款模型，输出 byte-for-byte 一致
- CLI、Python/Node/Rust 绑定、HTTP 服务、wasm 浏览器版多形态分发
- MCP server 供 Claude Desktop/Cursor 等调用文档转换工具
- LangChain/AutoGen/Microsoft Agent Framework 集成扩展包

## 适用场景

- 为 RAG 管线批量解析 PDF/Office 文档为 chunks
- 本地离线 OCR 与表格识别后导出 Markdown
- 给 AI agent 提供文档转换的 MCP 工具
- 在浏览器端完成隐私文档转换（数据不出本机）

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L25: match. docling.rs runs the same models from a single binary: PDF 4.3× faster
> L140: - **AI agents (MCP):** `docling-rs mcp` gives Claude Desktop, Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 137 --> 194
    line [141, 142, 143, 145, 148, 149, 152, 155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190]
```

2026-11-19 141 → 2026-12-18 190（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fcf7b641936e` · [字段定义](../../DATASET.md)*
