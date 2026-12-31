# projectmentor/hive-mind

⭐ 82 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/projectmentor/hive-mind) · [官网](https://hivemind.projectmentor.org) · 个人维护

**给 AI agent 提供跨模型、跨会话、跨机器的共享本地记忆基础设施**

HiveMind 以本地优先、点对点同步的方式为多个 AI agent 提供共享记忆：每台设备持有完整数据副本，agent 通过 CLI（hv remember/search/propose/decide）或 MCP 服务器在本地读写记录，设备间经私有网络（需 Tailscale）同步缺失记录，无需中心服务器或托管向量库。记录区分观察、假设、决策与证据，带出处与基于独立佐证设备数推导的置信度。支持 Claude Code、Hermes 的安装器自动接线，其他 MCP 客户端走集成契约。AGPL-3.0，声明为 alpha 软件，多机同步依赖 Tailscale。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先点对点复制，无中心记忆服务器或托管向量库
- 记录携带出处，置信度由独立设备佐证推导，重复陈述不增加置信度
- 提供 CLI 与版本化 agent 集成契约，含本地 stdio MCP 服务器
- 可选 hdash 只读仪表盘查看事实、决策与对等节点健康

## 适用场景

- 多个编码 agent 跨机器协作时延续此前的排查结论与设计决策
- 切换模型或换设备后让新 agent 检索既有事实与证据
- 离线设备（如手机）记录观察，重连后同步给其他 agent
- 团队中让独立复核 agent 追溯决策依据并挑战既有声明

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: HiveMind is the memory infrastructure for that team. Every device keeps its own copy of the hive. Agents can search
> L35: If you use Claude Code or Hermes, the installer can wire the agent's local integration for you. For an MCP client o
> L164: - **Claude Desktop and other compatible MCP hosts:** use the local stdio MCP server. Hosted assistants need a sepa

## 星数曲线

```mermaid
xychart-beta
    title "projectmentor/hive-mind 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 74 --> 83
    line [75, 76, 77, 78, 79, 80, 81, 82]
```

2026-12-02 75 → 2026-12-31 82（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9805ac686eec` · [字段定义](../../DATASET.md)*
