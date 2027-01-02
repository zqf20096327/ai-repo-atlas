# docling-project/docling.rs

⭐ 206 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**面向 LLM/RAG 用户把多格式文档转成 Markdown/JSON 的 Rust 转换器**

Python docling 的 Rust 移植，源自 IBM Research、现为 LF AI & Data 项目：将 PDF、Office、HTML、扫描件、音视频等转换为 Markdown、docling JSON 及 RAG chunks 等输出，单个静态二进制运行，无需 Python/PyTorch。PDF、图像、音频转换需下载 ONNX 模型（布局、OCR、TableFormer、Whisper）。提供 CLI、Rust/Python/Node/wasm 等多语言绑定、HTTP 服务器及 MCP 服务器，并兼容 MarkItDown、Marker、MinerU 的 API 以便迁移。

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

- 单静态二进制支持 PDF/Office/HTML/音视频转 Markdown、JSON、chunks
- 提供 MarkItDown、Marker、MinerU 三种导入替换迁移路径
- MCP 服务器接入 Claude Desktop/Cursor/VS Code；LangChain/LlamaIndex 集成包
- 浏览器端 wasm 运行（OCR 含），数据不出设备

## 适用场景

- 为 RAG 管线批量转换文档目录并生成 chunks
- 替代 Python docling 栈做无需 PyTorch 的文档转换
- 给 agent 框架（AutoGen/Microsoft Agent Framework）提供文档读取工具

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L28: match. docling.rs runs the same models from a single binary: a PDF converts
> L148: - **LangChain and LlamaIndex:** `pip install langchain-docling-rs` —

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling.rs 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 153 --> 209
    line [157, 162, 169, 171, 173, 177, 180, 184, 185, 187, 188, 190, 193, 194, 195, 199, 201, 205, 205]
```

2026-12-03 157 → 2027-01-02 205（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `93f800c10179` · [字段定义](../../DATASET.md)*
