# docling-project/docling.rs

⭐ 201 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**文档转 Markdown/JSON 的 Rust 实现，供 LLM 与 RAG 管线读取**

Python docling 的 Rust 移植，单个静态二进制将 PDF、Office、HTML、扫描件、音视频等文档转换为 Markdown、docling JSON 及其他输出格式。提供 CLI、Rust/Python/Node 库、wasm 浏览器版与 HTTP 服务器等多种形态；PDF 转换依赖 ONNX 模型（布局分析、OCR、TableFormer、Whisper，共不足 1 GB）。提供从 MarkItDown、Marker、MinerU 迁移的兼容 API 入口，并内置 MCP 服务器、LangChain/AutoGen 集成与 RAG 子系统。crates 各 crate 需同版本锁定升级。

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

- 单一静态二进制，无 Python/PyTorch 依赖，覆盖 docling 全部输入输出格式
- 提供 MarkItDown/Marker/MinerU 的导入替换式兼容 API
- 多形态分发：CLI、Python/Node/Rust 库、wasm 浏览器版、HTTP 服务器、MCP 服务器
- 支持 CUDA/TensorRT、DirectML、CoreML、WebGPU 可选加速

## 适用场景

- 把 PDF、Office、扫描件批量转换为 RAG 管线可用的 Markdown 与分块
- 为 Claude Desktop/Cursor 等提供文档转换的 MCP 工具
- 在浏览器本地（wasm）转换文档且数据不出设备
- 替换 MarkItDown/Marker/MinerU 而保留原有 API

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L137: - **A drop-in server for docling-serve:** it works as Open WebUI's Docling
> L142: - **AI agents (MCP):** `docling-rs mcp` gives Claude Desktop, Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 151 --> 205
    line [155, 156, 157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194, 195, 199, 201, 201]
```

2026-11-29 155 → 2026-12-28 201（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b0e86b93c74e` · [字段定义](../../DATASET.md)*
