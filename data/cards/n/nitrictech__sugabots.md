# nitrictech/sugabots

⭐ 103 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/nitrictech/sugabots) · [官网](https://sugabots.ai) · 组织维护

**自托管的人机协作工作区：创建 bots 与团队共同工作**

Sugabots 是一个自托管工作区，成员与 bots 在项目中协作：聊天记录、结果与审批对全员可见；bot 可通过 @ 提及互相协助。每个 bot 可绑定不同模型（Anthropic、OpenAI、兼容服务或本地模型），支持接入 Linear/Notion/Stripe/Jira/MCP/HTTP API 并设置工具审批，支持 webhook/GitHub 事件触发的自动化，bot 可在独立计算机上运行代码和浏览网页。Docker 一键安装，数据存储在本地安装中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目内多 bot 协作，bot 间可通过提及互相请求帮助
- 每个 bot 可配置不同模型，包括 OpenAI/Anthropic 兼容服务与本地模型
- MCP 连接器与工具审批机制，区分自动执行与需人工确认
- webhook/GitHub 事件触发的自动化与按 bot/模型统计的成本面板

## 适用场景

- 团队在共享项目中让 bot 起草回复并互相协作审核
- 把内部 API 和 SaaS 工具接入 bot 并控制审批流程
- 用定时或事件触发的自动化让 bot 执行例行任务

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Sugabots is a self-hosted workspace where members and bots work together.
> L52: Connect Anthropic, OpenAI, any OpenAI- or Anthropic-compatible service, or a

## 星数曲线

```mermaid
xychart-beta
    title "nitrictech/sugabots 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 90 --> 104
    line [91, 92, 94, 95, 97, 98, 99, 100, 101, 102, 103, 103]
```

2026-11-19 91 → 2026-12-18 103（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bd2e429a8ea4` · [字段定义](../../DATASET.md)*
