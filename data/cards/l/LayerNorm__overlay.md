# LayerNorm/overlay

⭐ 205 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/LayerNorm/overlay) · [官网](https://overlay.works/) · 组织维护

**团队与 AI agent 协作的统一工作区，分配任务并监督执行**

将团队成员、AI agent 与其工作产物放在同一工作区：每个 agent 有独立指令、工具与记忆，可自主工作、互相求助或向人提问；任务以列表/看板/时间线呈现，人与 agent 共享同一计划。提供 Web、Mac（Electron）、iPhone（Expo）、Chrome 扩展等多端，共用同一 Convex 后端；同步线程在服务器以工作流运行并逐步保存进度，私有线程仅在本机运行与存储。采用 Business Source License 1.1，source-available 而非开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 具备独立指令、工具与记忆，可互相协作并请求人工确认
- 100+ 应用连接、自定义 MCP 服务器与定时自动化
- 同步/私有双线程模式：服务端工作流或仅存本机
- Web、Mac、iPhone、Chrome 共用一套后端与代码库

## 适用场景

- 让 agent 分担产品发布中的具体任务并跟进状态
- 在频道中 @ agent 参与团队讨论并产出报告
- 通过 Gmail/GitHub/Slack/Notion 等连接器让 agent 操作现有工具

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### One workspace for your team and its AI agents
> L19: Each agent has its own instructions, tools and memory. They can work on their own, ask each other for help, and com
> L151: Overlay is **source-available**, not open source, under the Business Source License 1.1.

## 星数曲线

```mermaid
xychart-beta
    title "LayerNorm/overlay 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-19"]
    y-axis "stars" 200 --> 206
    line [201, 202, 203, 204, 205, 205]
```

2026-11-28 201 → 2026-12-19 205（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `725377e22fc4` · [字段定义](../../DATASET.md)*
