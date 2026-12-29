# 398894496-arch/KRouter

⭐ 81 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/398894496-arch/KRouter) · [官网](https://398894496-arch.github.io/KRouter/) · 个人维护 · 中文 README

**给编码 agent 提供本地 Markdown 长期记忆的 MCP 服务器**

本地优先的持久记忆层：将 agent 对话轮次以纯 Markdown 加 SQLite FTS5 与 vault 链接图存储，写入路径不调用 LLM token；读取路径默认离线由宿主模型判定，可选配置 GEMINI_API_KEY 启用亚秒级 Decision Gate。每次回答引用来源 Markdown 页面，vault 无匹配内容时返回拒绝而非猜测，决策变更通过 supersedes 前言标记淘汰旧页。以 MCP 服务器、Claude Code 插件、mcpb 安装包及 pip 包形式分发，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入路径 0 LLM token：纯 Markdown + SQLite FTS5 + vault 链接图索引
- 默认 100% 离线、零 API key，记忆可在 Obsidian 编辑并用 Git 版本化
- 回答引用来源页面，无匹配时严格拒绝（refusal gate）
- 确定性 supersedes 生命周期与 70 组预注册基准（含本地一键复现脚本）

## 适用场景

- 为 Claude Code/Codex/Cursor 等编码 agent 保留长期决策与偏好记忆
- 本地离线环境下管理可 Git 版本化的 agent 记忆库
- 需要回答可溯源且无匹配时明确拒绝的记忆场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Local-first, plain-Markdown persistent memory and MCP server for **Claude Code, Codex, Cursor, Claude Desktop, and a
> L91: |**Any local MCP client**|Official MCP Registry `io.github.398894496-arch/krouter` (VS Code, Copilot CLI, Gemini CL
> L98: *Advanced & extensions:* Python (`pip install krouter-memory`), JS/TS SDK & 7 agent frameworks (`docs/FRAMEWORKS.md

## 星数曲线

```mermaid
xychart-beta
    title "398894496-arch/KRouter 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 80 --> 82
    line [81, 81]
```

2026-12-26 81 → 2026-12-29 81（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3888e82a0f85` · [字段定义](../../DATASET.md)*
