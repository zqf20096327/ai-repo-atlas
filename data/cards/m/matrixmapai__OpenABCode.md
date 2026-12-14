# matrixmapai/OpenABCode

⭐ 494 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/matrixmapai/OpenABCode) · [官网](https://openabcode.com) · 个人维护

**给开发者用的终端编码 agent，按任务路由到合适模型**

OpenABCode 是一个终端编码 agent CLI，按任务类型将开发工作动态路由到不同模型家族：Google 生态任务路由到 Gemini，代码审查与测试路由到 ChatGPT，其余任务路由到 Claude。路由决策记录在会话 JSONL 中可审计，手动覆盖记为 veto 反馈；路由规则、启发式关键词、文件扩展名映射与默认 provider 可通过全局或项目级 settings.json 自定义。README 说明其不含内置权限系统，建议以容器/沙箱方式运行以获得更强隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型在 Claude/ChatGPT/Gemini 间自动路由
- 路由决策存入会话 JSONL，支持审计与 veto 反馈记录
- 路由规则与默认 provider 可全局/项目级自定义
- 提供 Docker、micro-VM、策略沙箱三种容器化隔离模式

## 适用场景

- 希望不同开发任务自动分配给不同模型家族的终端编码工作流
- 需要审计每次模型路由决策的团队开发
- 在容器/沙箱中隔离运行编码 agent

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **OpenABCode** is a coding agent that dynamically routes development tasks to the best-fit model:
> L53: When Route is on, the footer shows the configured execution models. Route works as long as at least two model famil

## 星数曲线

```mermaid
xychart-beta
    title "matrixmapai/OpenABCode 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 489 --> 494
    line [490, 492, 493, 493]
```

2026-12-10 490 → 2026-12-14 493（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `932b3238966c` · [字段定义](../../DATASET.md)*
