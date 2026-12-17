# lpaiu-cs/osk-system

⭐ 165 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**面向 LLM agent 的本地 Markdown 记忆运行时与 Obsidian 仓库模板**

以 Python 引擎通过 stdio 暴露 MCP 工具，将 agent 会话按规则沉淀为带来源引用的 Markdown 知识节点，检索用 BM25，仓库兼容 Obsidian 图谱浏览，同步用 Git。会话钩子适配 Claude Code、Codex、Kiro、Antigravity 四个宿主，在固定回合触发回顾与提炼。节点分 Scope/Domain/Person 三个空间，支持受保护区域与变更集审批。状态为开发者公开 beta，macOS 日常使用未验证，治理文档目前为韩文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 节点带 derived-from 引用，可从知识回溯到具体对话轮次
- 同一主张更新既有节点而非复制， hub 随主题增长分裂分支
- 受保护区域的编辑以 approved snapshot 与 changeset 形式可审可回退
- 多设备记录按因果 DAG 而非时间戳判定

## 适用场景

- 让 coding agent 在会话间保留项目决策与来源依据
- 在 Obsidian 中浏览和编辑 agent 沉淀的知识图谱
- 对 agent 记忆做来源可追溯的审计与复核

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L142: A Python engine exposes MCP tools over stdio, stores knowledge in Markdown,
> L145: support **Codex, Claude Code, Kiro and Antigravity**. See the

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 66 --> 174
    line [76, 75, 76, 163, 165, 165]
```

2026-11-10 76 → 2026-12-17 165（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `819660dbcaa9` · [字段定义](../../DATASET.md)*
