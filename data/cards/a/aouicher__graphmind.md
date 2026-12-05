# aouicher/graphmind

⭐ 219 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/aouicher/graphmind) · [官网](https://getgraphmind.com) · 个人维护

**把代码库转为知识图谱供 AI 助手查询的本地 MCP 工具集**

GraphMind 将代码库解析为函数级知识图谱（tree-sitter，30+ 语言），叠加符号语义向量检索与跨会话持久记忆层，通过 25 个 MCP 工具供 AI 编程助手查询死代码、依赖关系与影响范围，并自动写入 Claude Code/Cursor/VS Code 等的 MCP 配置、hooks 与 skill。全部本地运行，无云端依赖与遥测。macOS 提供 .dmg 桌面应用，Linux/Windows 仅 CLI，源码用 Cargo 构建。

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

- AST 级函数知识图谱，tree-sitter 支持 30+ 语言
- 25 个 MCP 工具，自动配置 Claude Code/Cursor/VS Code 等 MCP 入口
- 本地 ONNX/OpenAI/Voyage AI 三种嵌入后端
- 跨会话持久记忆与跨仓库依赖链接

## 适用场景

- 让 Claude Code/Cursor 理解大型代码库的架构与依赖
- 查询死代码、改动影响范围等问题而不读全库
- 在多项目中维护 AI 可记住的决策与约定

## 场景标签

`知识图谱` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: GraphMind turns your codebase into a knowledge graph your AI can query, navigate, and remember. Ask about dead code,
> L10: Up to **5,700× fewer tokens** than raw search (~10M tokens saved per session). Works with Claude Code, Cursor, Wind
> L23: 1. **Structural graph** — function-level knowledge graph per repo (AST-based, tree-sitter, 30+ languages)

## 星数曲线

```mermaid
xychart-beta
    title "aouicher/graphmind 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-05"]
    y-axis "stars" 215 --> 220
    line [217, 216, 218, 219, 219]
```

2026-11-02 217 → 2026-12-05 219（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `15ca187edb4b` · [字段定义](../../DATASET.md)*
