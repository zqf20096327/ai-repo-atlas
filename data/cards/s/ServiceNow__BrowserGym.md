# ServiceNow/BrowserGym

⭐ 1,464 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ServiceNow/BrowserGym) · 组织维护

**Web agent 研究的 Gym 环境框架：统一基准与任务接口**

面向 web 任务自动化研究的 Gym 环境框架，将 MiniWoB、WebArena、WorkArena、AssistantBench 等多个基准统一为 gymnasium 环境接口，研究者可通过继承 AbstractBrowserTask 类自行设计新基准。提供 browsergym-core/experiments 等分层 pip 包，需安装 playwright chromium；各基准有独立额外安装步骤。明确声明定位为研究框架而非消费者产品。配套演示 agent 以 openai 为后端，AgentLab 用于在基准上实现、测试与评估 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 MiniWoB、WebArena、WorkArena 等 10 个基准统一为 gymnasium 环境
- 继承 AbstractBrowserTask 类即可设计新 web 基准
- 分层 pip 包：core（仅开放任务）/experiments（实验工具）/全量安装
- 提供 demo agent 与 AgentLab 评估框架

## 适用场景

- 在同一接口下测试自己的 web agent 于多个基准
- 为研究需求定制新的 web 任务基准
- 用 demo agent 快速上手 web 任务自动化实验

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: > BrowserGym is meant to provide an open, easy-to-use and extensible framework to accelerate the field of web agent
> L29: > A seamless framework to implement, test, and evaluate your web agents on all BrowserGym benchmarks.
> L35: BrowserGym includes the following benchmarks by default:

## 星数曲线

```mermaid
xychart-beta
    title "ServiceNow/BrowserGym 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 1444 --> 1465
    line [1445, 1447, 1448, 1449, 1450, 1451, 1452, 1453, 1456, 1457, 1456, 1460, 1462, 1463, 1464, 1463, 1464, 1464]
```

2026-11-23 1,445 → 2026-12-22 1,464（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `01c4a1fdc599` · [字段定义](../../DATASET.md)*
