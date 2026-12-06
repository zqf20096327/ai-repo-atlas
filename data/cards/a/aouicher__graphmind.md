# aouicher/graphmind

⭐ 219 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aouicher/graphmind) · [官网](https://getgraphmind.com) · 个人维护

**把代码库变成可被 AI 助手查询的知识图谱的本地 MCP 工具集**

GraphMind 将代码库解析为函数级知识图谱（基于 tree-sitter 的 AST，支持 30+ 语言），并叠加符号向量检索（本地 ONNX/OpenAI/Voyage）、跨会话持久记忆与跨项目依赖链接，通过 25 个 MCP 工具暴露给 AI 助手。提供 CLI 与 macOS/Windows 桌面应用，可一键配置 Claude Code、Cursor、VS Code 等。全部本地运行，无云端与遥测；Linux/Windows 仅支持 CLI。安装脚本带 SHA256 校验，git 钩子触发图谱重建与推送影响检查。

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

- 25 个 MCP 工具，支持 Claude Code/Cursor/Windsurf/Zed/Continue 等 MCP 客户端
- 函数级知识图谱（tree-sitter AST，30+ 语言）+ 符号向量检索
- 声明式持久记忆跨会话保存决策与约定，支持跨项目链接
- 全部本地运行：无云、默认无开放端口、无遥测

## 适用场景

- 让 AI 助手回答死代码、依赖关系、改动影响面等架构问题
- 多项目间追踪共享依赖
- 跨会话保留团队代码约定与决策记忆

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L8: GraphMind turns your codebase into a knowledge graph your AI can query, navigate, and remember. Ask about dead code,
> L23: 1. **Structural graph** — function-level knowledge graph per repo (AST-based, tree-sitter, 30+ languages)
> L28: Everything runs locally. No cloud. No open ports by default. No telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "aouicher/graphmind 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-27", "2026-12-06"]
    y-axis "stars" 215 --> 220
    line [216, 218, 219, 219]
```

2026-11-06 216 → 2026-12-06 219（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4c14aee776b1` · [字段定义](../../DATASET.md)*
