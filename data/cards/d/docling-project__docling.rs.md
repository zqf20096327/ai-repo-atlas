# docling-project/docling.rs

⭐ 205 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/docling-project/docling.rs) · 组织维护

**docling 的 Rust 移植：为 LLM/RAG 管线转换 PDF、Office、音频等文档**

IBM docling 的 Rust 实现，单静态二进制将 PDF、Office、HTML、扫描件、音频视频转换为 Markdown、docling JSON、HTML、LaTeX、RAG chunks 等格式，内置版面分析、表格识别（TableFormer）与 OCR（ONNX 模型，含 Whisper 转录），声明不依赖 Python/PyTorch。提供 CLI、Rust crate、Python/Node 包、wasm 浏览器版、HTTP 服务及 MCP server，另含兼容 MarkItDown、Marker、MinerU 的导入迁移路径。模型下载需单独执行一次；视频帧采样为可选依赖 ffmpeg。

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

- 单二进制支持文档/音频/视频到 Markdown、JSON、chunks 等多格式转换
- 内置 ONNX 模型：版面分析、TableFormer、OCR、Whisper/Parakeet 转录
- 多语言接入面：CLI、Rust、Python、Node.js、wasm、C 头文件、HTTP 服务
- MCP server 与 LangChain/AutoGen/Agent Framework 集成包

## 适用场景

- 为 RAG 管线批量解析 PDF/Office 文档为可检索 chunks
- 本地无 Python 环境时用单二进制做文档转换与 OCR
- 通过 MCP 让 Claude Desktop/Cursor 等 agent 读取文档
- 浏览器端离线转换文档（wasm，数据不出本机）

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: **docling.rs** converts documents — PDF, Office, HTML, scans, audio — into
> L17: Markdown, docling JSON and the other shapes an LLM or a RAG pipeline can
> L26: recognition and OCR. docling has the models for that, and a Python stack to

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9e8955511036` · [字段定义](../../DATASET.md)*
