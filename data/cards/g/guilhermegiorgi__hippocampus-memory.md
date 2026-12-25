# guilhermegiorgi/hippocampus-memory

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/guilhermegiorgi/hippocampus-memory) · 个人维护

**给 AI 代理提供共享 Markdown 记忆的 MCP/REST 服务**

Hippocampus 以服务器形式为多个 AI 代理提供共享记忆：笔记为带类型 frontmatter 的 Markdown，支持 wikilink 连接与日期化溯源；任务记录含指派人与状态，可在代理间交接；启用 Git 时以代理身份提交变更作为审计轨迹。代理通过 REST 或 MCP 读写，凭 Bearer 凭证区分 owner/curator/collaborator 角色，托管 MCP 客户端可经 OAuth 接入；搜索含文本检索与链接遍历，文档检索为可选 embeddings 存储。提供 Docker 演示脚本与入门指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带类型 frontmatter 与日期化溯源的共享 Markdown 笔记
- 任务交接机制：指派、状态与日期化历史
- Git 提交按认证代理命名，形成审计轨迹
- REST 与 MCP 双接口，Bearer 角色与 OAuth 支持

## 适用场景

- 让多个代理会话共享同一份项目记忆与决策记录
- 在代理之间正式交接任务并保留历史
- 需要 Git 审计追踪的代理协作环境

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Hippocampus gives AI agents a shared Markdown memory with sourced notes, task handoffs, and a Git audit trail.
> L44: - **Agents** read and write through REST or MCP. Bearer credentials identify
> L50: - **Git** records note and task changes under the authenticated agent's name

## 星数曲线

```mermaid
xychart-beta
    title "guilhermegiorgi/hippocampus-memory 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-25"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-10 6 → 2026-12-25 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `392a83c1ab06` · [字段定义](../../DATASET.md)*
