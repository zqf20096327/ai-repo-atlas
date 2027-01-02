# gonzaroman/IHMT-MEMORY

⭐ 39 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gonzaroman/IHMT-MEMORY) · [官网](https://gonzaroman.github.io/IHMT-MEMORY/) · 个人维护

**给 AI 编程 agent 提供跨会话长期记忆的本地文件树 MCP 服务器**

以 stdio MCP 服务器形式为 AI 编程 agent 提供长期记忆：知识以纯文本文件递归树存储，查询沿 root→branch→leaf 走树检索，无需向量数据库与第三方依赖，仅用 Python 标准库。旧事实被标记 OUTDATED 保留为历史，歧义时反问而非猜测。Claude Code 官方支持，Codex 与 opencode 已测试，其他支持本地 MCP 的 agent 按说明配置。支持 CLI、图形界面（本地 http.server，仅回环监听）与 Python 库三种用法。Windows 说明未测试。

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

- 记忆为本地纯文本文件树，可复制、备份、版本控制
- 树式检索，读取文件数受限于树深度而非存储量（报告 200–900 tokens）
- 时间感知：变更后旧值标记 OUTDATED 并保留历史
- Claude Code、Codex、opencode 共享同一份记忆

## 适用场景

- 让 Claude Code 记住项目决策与环境配置，跨会话不用重复说明
- 在多个编程 agent 之间共享同一份长期记忆
- 把笔记与代码文件摄入本地记忆库并检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L153: A universal, domain-agnostic long-term memory for LLMs, stored as a recursive tree of plain files on
> L218: `mcp_server.py` exposes the tree to Claude Code as nine tools in three families: long-term memory,
> L36: > **Compatibility.** Officially supported: **Claude Code**. Also tested: **Codex** (CLI and the

## 星数曲线

```mermaid
xychart-beta
    title "gonzaroman/IHMT-MEMORY 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-31", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [39, 38, 39, 39]
```

2026-12-03 39 → 2027-01-02 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e73bfcbd896a` · [字段定义](../../DATASET.md)*
