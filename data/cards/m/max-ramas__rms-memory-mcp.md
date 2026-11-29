# max-ramas/rms-memory-mcp

⭐ 66 · Rust · MIT · 推送 2026-11-10 · [GitHub](https://github.com/max-ramas/rms-memory-mcp) · [官网](https://rms-ds.com/) · 个人维护

**为 AI 编码 Agent 提供本地持久化跨 IDE 记忆的 MCP 服务器**

Rust 编写的本地 MCP 服务器，把项目上下文存入集中式 Markdown 库，供 Cursor、Zed、Claude Code 等 MCP 兼容 IDE 读写，避免每次会话重复说明架构。检索层用 LanceDB 向量搜索与 Tantivy 全文检索混合召回，默认嵌入模型为 multilingual-e5-small，可切换本地 Ollama；提供 AST Markdown 分块、知识图谱、会话检查点、凭据拒绝写入、多项目路由等功能。命令行版免费，另有付费 Tauri 桌面 GUI 作为可选配套。提供 macOS/Windows/Linux 安装包与一键安装脚本。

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

- Markdown 为事实源 + LanceDB 向量与 Tantivy 全文混合检索
- 支持本地 Ollama 嵌入模型，数据不出本机
- MCP 工具覆盖搜索、写入、检查点、知识图谱与会话延续
- rms-memory install 自动接入支持的 IDE，支持 HTTP 本地传输

## 适用场景

- 在多个 IDE/Agent 间切换开发时保留项目架构决策上下文
- 本地索引 Obsidian 库供 Agent 只读检索
- 为 LLM 记忆检索设置分数阈值与注入长度上限
- 检测并拒绝写入包含 API 令牌的笔记

## 场景标签

`Agent 记忆` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Persistent, local-first memory for your AI coding agents.**
> L43: You're developing a single project but switching between different agents — Cursor, Zed, Claude Code, OpenCode, Dee
> L45: **RMS Memory MCP** bridges this gap: a single, isolated, centralized Markdown vault — perfectly structured for LLM 

## 星数曲线

```mermaid
xychart-beta
    title "max-ramas/rms-memory-mcp 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 38 --> 68
    line [40, 43, 61, 62, 40, 65, 66, 66]
```

2026-10-27 40 → 2026-11-29 66（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ce13777bb152` · [字段定义](../../DATASET.md)*
