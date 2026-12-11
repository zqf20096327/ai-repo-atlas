# aouicher/graphmind

⭐ 220 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/aouicher/graphmind) · [官网](https://getgraphmind.com) · 个人维护

**把代码库建成知识图谱供 AI 助手查询与记忆的本地 MCP 工具集**

GraphMind 以 tree-sitter AST 解析 30+ 语言，为代码库构建函数级知识图谱，叠加符号向量搜索（本地 ONNX/OpenAI/Voyage）与跨会话持久记忆存储，并维护多仓库间的依赖链接。通过 25 个 MCP 工具接入 Claude Code、Claude Desktop、Cursor、VS Code 等兼容客户端，提供 setup/init 命令自动写入各工具的 MCP 配置、git hooks 与 /gm 技能。全部本地运行，默认无云端、无遥测。提供 macOS 桌面应用与跨平台 CLI。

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

- tree-sitter AST 构建函数级知识图谱，支持 30+ 语言
- 25 个 MCP 工具，自动配置 Claude Code/Cursor/VS Code 等客户端
- 符号向量搜索支持本地 ONNX、OpenAI、Voyage 三种嵌入后端
- 声明式持久记忆跨会话保存决策与约定，支持跨项目依赖链接

## 适用场景

- 让 AI 助手回答死代码、依赖关系、影响范围等基于代码结构的问题
- 降低 AI 会话中重复读取代码库的 token 消耗
- 在多个注册仓库间维护共享依赖的可视性
- 跨会话保存团队架构决策与编码约定供 AI 记忆

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L8: GraphMind turns your codebase into a knowledge graph your AI can query, navigate, and remember. Ask about dead code,
> L10: Up to **5,700× fewer tokens** than raw search (~10M tokens saved per session). Works with Claude Code, Cursor, Wind
> L23: 1. **Structural graph** — function-level knowledge graph per repo (AST-based, tree-sitter, 30+ languages)

## 星数曲线

```mermaid
xychart-beta
    title "aouicher/graphmind 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-27", "2026-12-09", "2026-12-11"]
    y-axis "stars" 217 --> 221
    line [218, 219, 220, 220]
```

2026-11-12 218 → 2026-12-11 220（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ba708d45b183` · [字段定义](../../DATASET.md)*
