# ix-infrastructure/Ix

⭐ 1,371 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ix-infrastructure/Ix) · [官网](https://ix-infra.com/) · 组织维护

**代码仓库结构图谱 CLI：为人和 AI 提供可查询的代码库记忆**

用 tree-sitter 解析仓库，把符号、调用、导入关系持久化为本地图数据库（ArangoDB，经 Docker 运行），提供 ix map/explain/trace/impact 等查询命令与 Compass 可视化。AI 客户端通过 stdio MCP server 访问同一图谱，安装器可向 Claude Code、Codex、Cursor、VS Code、Gem CLI、OpenClaw、opencode 注册；另提供 Claude Code skill 格式的 agent 技能安装器。支持 27 种语言的符号抽取。预编译包覆盖 Apple Silicon、Linux 与 Windows x86-64，Intel Mac 需 Homebrew 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 解析 27 种语言，生成持久化符号/调用/导入图谱
- stdio MCP server 供任意 MCP 客户端共享图谱工具
- 查询输出支持 --format llm 的 token 极简格式
- 本地运行，图谱跨会话保留在用户机器上

## 适用场景

- 让 coding agent 通过 MCP 查询代码结构而非整文件粘贴
- 追踪函数调用链与评估改动影响面
- 跨会话保留仓库架构理解，避免每次重读代码

## 场景标签

 · 领域:开发者工具/代码理解

## 证据(README 行号)

> L6:  Ix parses your repository into a persistent system graph of symbols, calls, imports and relationships
> L66: imports, and persists them as a graph in a local backend: ArangoDB plus the memory
> L86: Ix ships a stdio MCP server, so any MCP-capable client can use the same graph tools.

## 星数曲线

```mermaid
xychart-beta
    title "ix-infrastructure/Ix 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1343 --> 1373
    line [1345, 1347, 1349, 1353, 1356, 1357, 1358, 1360, 1363, 1364, 1365, 1366, 1367, 1368, 1369, 1371, 1371]
```

2026-12-03 1,345 → 2027-01-01 1,371（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `51ce35a7e153` · [字段定义](../../DATASET.md)*
