# lpaiu-cs/osk-system

⭐ 75 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护

**为 LLM agent 提供本地 Markdown 溯源记忆库的 MCP 运行时**

Python 引擎通过 stdio 暴露 MCP 工具，将 agent 会话按宪法规则提炼为带出处引用的 Markdown 知识节点，存于本地 vault，检索用 BM25；节点记录 derived-from 溯源到具体对话轮次，按 Scope/Domain/Person 三个空间组织，保护区域的编辑以 approved snapshot 与 changeset 形式可审可回滚。捕获与周期回顾依赖 Claude Code、Codex、Kiro、Antigravity 的 hooks 适配器；当前为 developer public beta，macOS 日常使用未经充分验证，详细治理文档为韩文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP over stdio 提供 agent 记忆读写工具，存储为本地 Markdown
- 节点引用对话轮次（derived-from），证据变更沿引用传播触发 recheck
- 保护区域编辑以 approved snapshot 与 changeset 记录，可批准或回滚
- BM25 检索；Obsidian 图谱与 Git 同步为可选功能

## 适用场景

- 让编码 agent 在下个会话自动带上项目积累的决策记忆
- 要求 agent 结论能溯源到原始对话证据的团队
- 在 Obsidian 中浏览 agent 生成的知识图谱并人工维护

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L142: A Python engine exposes MCP tools over stdio, stores knowledge in Markdown,
> L145: support **Codex, Claude Code, Kiro and Antigravity**. See the
> L9:  Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-26", "2026-11-30"]
    y-axis "stars" 74 --> 77
    line [76, 75, 75]
```

2026-10-28 76 → 2026-11-30 75（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `953c7fb0c9d4` · [字段定义](../../DATASET.md)*
