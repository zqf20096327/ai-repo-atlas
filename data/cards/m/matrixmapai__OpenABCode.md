# matrixmapai/OpenABCode

⭐ 492 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/matrixmapai/OpenABCode) · [官网](https://openabcode.com) · 个人维护

**面向开发者的终端编码代理，按任务类型自动路由到不同模型**

以 CLI 形式提供的终端编码代理：内置 Route 路由机制，将 Google 生态开发任务路由到 Gemini、代码审查与测试路由到 ChatGPT、其余任务路由到 Claude，路由决策写入会话 JSONL 供审计，支持手动覆盖并记录为 veto 反馈。路由规则、启发式关键词、文件扩展名映射与默认 provider 可在全局或项目级 settings.json 中自定义。README 明确说明不内置权限系统，提供 Gondolin 扩展、Docker、OpenShell 三种容器化/沙箱隔离模式，并有 npm 依赖供应链加固措施。安装支持托管脚本、npm/bun/brew。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型自动路由：Gemini/ChatGPT/Claude 三类模型家族
- 路由决策存入会话 JSONL，手动覆盖记录为 veto 反馈
- settings.json 支持全局/项目级自定义路由规则
- 提供 Gondolin 微虚拟机、Docker、OpenShell 三种沙箱隔离方案

## 适用场景

- 希望在终端用一个 CLI 同时使用多个模型家族进行编码
- 按任务类型（Google 生态/审查测试/通用开发）自动分配模型
- 需要在容器或沙箱中隔离运行编码代理
- 审计每次路由决策并保留手动覆盖记录

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **OpenABCode** is a coding agent that dynamically routes development tasks to the best-fit models:
> L81: |**@openabcode/coding-agent**|Route-first terminal coding agent CLI|
> L83: |**@openabcode/ai**|Unified multi-provider LLM API (OpenAI, Anthropic, Google, etc.)|

## 星数曲线

```mermaid
xychart-beta
    title "matrixmapai/OpenABCode 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 489 --> 493
    line [490, 492]
```

2026-12-10 490 → 2026-12-12 492（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b841f5731083` · [字段定义](../../DATASET.md)*
