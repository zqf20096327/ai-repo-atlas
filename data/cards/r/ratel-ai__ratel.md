# ratel-ai/ratel

⭐ 588 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ratel-ai/ratel) · [官网](https://www.ratel.sh/) · 组织维护

**自托管的 AI agent 持续改进平台：读取运行轨迹并给出修复**

Ratel 是一个自托管的 AI agent 平台：agent 向其发送 OTLP 轨迹、SDK 事件与工具/技能目录，平台分析流量并呈现 agent 的错误、用户请求主题与可改进项，输出健康信号、工作流、意图聚类、工具浏览器等 readings。部署为一个应用加一个 Postgres 数据库，通过 Docker Compose 运行，无本地构建。模型 key 可选：无 key 时不发起模型调用，需要模型的分析自动跳过；用户可通过环境变量选择模型服务商，主动式 agent 仅支持 Claude。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管：一个应用 + 一个 Postgres，一键安装脚本与云部署脚本
- 接收 OTLP 轨迹/SDK 事件/目录同步，按项目 API key 鉴权
- 模型 key 可选，无 key 时相关 readings 自动跳过
- 通过 MODEL_PROVIDER 支持 Claude/OpenAI/Google Cloud/Bedrock/网关或自建服务器

## 适用场景

- 在自己基础设施上观测 agent 的运行行为与失败点
- 分析用户向 agent 提出的请求主题与意图聚类
- 在私有环境中收集 agent 工具与技能的使用数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: Ratel is a self-hosted platform for AI agents. Your agent sends it traces and its catalog of tools and skills. Rate
> L19: It is for anyone building or running an agent who wants to see how it behaves and keep that data on their own machi
> L28: You choose who serves the models, in the environment. `MODEL_PROVIDER` names the vendor of the text models: Claude 

## 星数曲线

```mermaid
xychart-beta
    title "ratel-ai/ratel 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13"]
    y-axis "stars" 560 --> 590
    line [562, 563, 564, 566, 567, 566, 568, 569, 572, 573, 576, 581, 582, 585, 586, 587, 588]
```

2026-11-14 562 → 2026-12-13 588（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c206f2458c63` · [字段定义](../../DATASET.md)*
