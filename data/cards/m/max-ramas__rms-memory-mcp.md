# max-ramas/rms-memory-mcp

⭐ 66 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/max-ramas/rms-memory-mcp) · [官网](https://rms-ds.com/) · 个人维护

**给 AI 编码代理提供跨 IDE 持久本地记忆的 MCP 服务器**

Rust 编写的 MCP 服务器：以 Markdown 库为单一事实来源，供 Claude Code、Cursor、Zed 等兼容 MCP 的 IDE 读写项目上下文，避免每次会话重复说明架构。检索层用 LanceDB 嵌入向量加 Tantivy 全文搜索的混合召回，默认 fastembed + multilingual-e5-small 多语言嵌入，可选本地 Ollama 模型；另支持 Tree-sitter 代码语义索引、知识图谱、会话检查点、Obsidian 库只读挂载。MCP 服务器 MIT 免费且完全本地运行，配套可视化 GUI 为付费桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 库为事实来源 + LanceDB/Tantivy 混合检索
- 支持 Rust/Go/Python 等 17 种语言的 Tree-sitter 语义代码索引
- 多 IDE 自动接线安装（rms-memory install）与 HTTP/stdio 双传输
- 凭据拒绝写入、软失效 supersede、检查点与多项目联邦搜索

## 适用场景

- 在多个 IDE 与编码代理之间共享同一份项目记忆
- 把现有 Obsidian 知识库只读接入 AI 代理检索
- 为大型代码库建立可检索的架构决策与规则笔记

## 场景标签

`知识库管理` `知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L45: **RMS Memory MCP** bridges this gap: a single, isolated, centralized Markdown vault — perfectly structured for LLM 
> L56: |🔍 **Hybrid Retrieval (LanceDB)**|Embedded Vector Search + Tantivy Full-Text Search for zero-fail context hits.|
> L87: |🖥️ **Optional Companion GUI**|Paid Tauri desktop app: visual Markdown/graph editor, Git & Vault sync, Doctor dashb

## 星数曲线

```mermaid
xychart-beta
    title "max-ramas/rms-memory-mcp 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-11-24 66 → 2026-12-23 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `90761a9819ca` · [字段定义](../../DATASET.md)*
