# max-ramas/rms-memory-mcp

⭐ 66 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/max-ramas/rms-memory-mcp) · [官网](https://rms-ds.com/) · 个人维护

**为 AI 编码 Agent 提供本地持久化跨 IDE 记忆的 MCP 服务器**

以 Rust 编写的 MCP 服务器：维护项目外的集中式 Markdown 记忆库，供 Claude Code、Cursor、Zed 等兼容 MCP 的 IDE 读写，避免每个会话重复解释架构。检索层用 LanceDB 向量搜索加 Tantivy 全文检索，默认嵌入模型为 multilingual-e5-small，可切换本地 Ollama 模型；提供知识图谱、代码语义索引、会话检查点、凭据拒绝写入等机制，全部本地运行、无云依赖。可选配套 GUI 为单独付费的桌面应用。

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

- Markdown 为源、LanceDB 向量 + Tantivy 全文的混合检索
- 支持接入本地 Ollama 嵌入模型，嵌入在本机计算
- rms-memory install 自动扫描并接入支持的 IDE
- 凭据格式检测拒绝写入 token/私钥

## 适用场景

- 多个 IDE/Agent 之间共享项目架构决策记忆
- 本地优先场景下给编码 Agent 加持久上下文
- 索引已有 Obsidian vault 供 Agent 只读检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L43: You're developing a single project but switching between different agents — Cursor, Zed, Claude Code, OpenCode, Dee
> L45: **RMS Memory MCP** bridges this gap: a single, isolated, centralized Markdown vault — perfectly structured for LLM 

## 星数曲线

```mermaid
xychart-beta
    title "max-ramas/rms-memory-mcp 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-11-27 66 → 2026-12-26 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a609ce5ad4ec` · [字段定义](../../DATASET.md)*
