# wandercom/kindex

⭐ 53 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/wandercom/kindex) · [官网](https://wandercom.github.io/kindex/) · 组织维护

**本地知识图谱，让多个 MCP 编码 agent 共享记忆**

Python 编写的本地知识图谱索引，提供 `kin` CLI 与 `kin-mcp` MCP 服务器两种形态。图存储为本地 SQLite（`~/.kindex/` 与仓库 `.kin/`），带类型节点、来源追溯、衰减与 Dream 合并机制，按 token 预算注入上下文。供使用 Claude Code、Codex、Gemini CLI 等支持 MCP 的 agent 的开发者使用，实现跨会话、跨厂商的决策与约束共享。许可为 BSL 1.1，pip/uv 安装，Homebrew 与 apt 包尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 作为各 MCP agent 共读共写的本地知识图谱（SQLite，数据留在本机）
- 加权知识图：类型节点、来源追溯、衰减与 Dream 后台合并
- MCP 服务器暴露 50+ 原生工具，按 token 预算控制上下文注入
- 提供各 agent 的一键接入脚本与 Claude Code 插件形态

## 适用场景

- 多个编码 agent 之间交接决策、约束与工程上下文
- 跨会话和重启保持项目知识的连续性
- 多个 agent 并行工作时做实时协调

## 场景标签

`编码 Agent` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Claude Code, Codex, Gemini CLI, Google Antigravity, OpenCode, Cursor, and other MCP-capable agents each remember fo
> L97: |`mcp`|`kin-mcp` MCP server (for Claude Code, Codex, Gemini, Antigravity, OpenCode, Cursor, etc.)|

## 星数曲线

```mermaid
xychart-beta
    title "wandercom/kindex 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-27", "2026-12-18"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-19 51 → 2026-12-18 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `534303a2e623` · [字段定义](../../DATASET.md)*
