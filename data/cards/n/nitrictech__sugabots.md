# nitrictech/sugabots

⭐ 101 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/nitrictech/sugabots) · [官网](https://sugabots.ai) · 组织维护

**自托管的成员与 AI bot 协作工作区**

自托管工作区：用户创建 bot，与团队成员一起加入项目，运行可调用内置工具与 MCP 连接器的聊天。每个 bot 可绑定不同模型（Anthropic、OpenAI、兼容服务或本地模型），bot 之间可在同一聊天中互相引用协作；连接 Linear、Notion、Stripe 等服务时支持工具执行审批；支持 webhook/GitHub 事件触发的自动化，bot 可在专属计算机上运行代码与浏览网页。数据存于本地安装，提供按 bot 与模型的用量成本统计。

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

- 每个 bot 可绑定不同模型，含本地模型与 OpenAI/Anthropic 兼容服务
- bot 可在同一聊天中互相引用协作
- 工具连接器支持人工审批（哪些立即执行、哪些需确认）
- webhook/GitHub 事件触发自动化，bot 可运行代码并浏览网页

## 适用场景

- 团队与多个 AI bot 在同一项目中共享聊天与结果
- 让 bot 定时或按事件执行例程并汇报给团队
- 接入 Linear/Jira/Stripe 等 API 让 bot 代为执行工作并可控审批

## 场景标签

`多智能体` `聊天机器人` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Sugabots is a self-hosted workspace where members and bots work together.
> L52: Connect Anthropic, OpenAI, any OpenAI- or Anthropic-compatible service, or a

## 星数曲线

```mermaid
xychart-beta
    title "nitrictech/sugabots 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 50 --> 105
    line [54, 60, 79, 86, 89, 91, 92, 94, 95, 97, 98, 99, 100, 101, 101]
```

2026-11-08 54 → 2026-12-08 101（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4ba7a1788a71` · [字段定义](../../DATASET.md)*
