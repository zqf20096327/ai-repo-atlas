# matrixmapai/OpenABCode

⭐ 496 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/matrixmapai/OpenABCode) · [官网](https://openabcode.com) · 个人维护

**终端编码 Agent：按任务类型自动路由到合适的模型**

OpenABCode 是运行于终端的开源编码 Agent，核心机制是 Route 路由：由分类器模型判定任务类别，将 Google 生态开发任务路由到 Gemini、代码审查与测试路由到 ChatGPT、其余任务路由到 Claude，至少配置两个模型族即可启用。路由规则、关键词、文件扩展名映射可在全局或项目级 settings.json 中自定义；每次路由决策写入会话 JSONL 供审计，人工改选记为 veto 反馈。产品本身无内置权限系统，README 给出微 VM、Docker、OpenShell 三种容器化隔离方案。通过安装脚本、npm、bun 或 brew 安装，AGPL-3.0 许可。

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

- 分类器驱动的任务级模型路由，路由决策存入会话 JSONL 可审计
- 路由规则、启发式关键词、文件扩展映射可在 settings.json 全量覆盖定制
- 启用 Route 前发送分类器测试请求，失败则保持关闭并显示错误
- 三种容器化/沙箱隔离模式（Gondolin 微 VM、Docker、OpenShell）

## 适用场景

- 在终端用多个模型家族分工完成编码任务以控制成本
- 按项目自定义哪些任务类型路由到哪个模型
- 需要沙箱环境运行有文件与网络权限的编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **OpenABCode** is an open-source AI coding agent for the terminal that routes each task to the best-fit model, so yo
> L54: When Route is on, the footer shows the configured execution models, or `Route inactive` with the reason when Route 

## 星数曲线

```mermaid
xychart-beta
    title "matrixmapai/OpenABCode 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 482 --> 498
    line [490, 492, 493, 494, 483, 484, 485, 486, 487, 488, 491, 496, 494, 493, 497, 496, 496]
```

2026-12-10 490 → 2027-01-02 496（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `67be69597c1b` · [字段定义](../../DATASET.md)*
