# Banhmimohanh/adaptive-multi-agent-v3.2-omo

⭐ 6 · Python · 推送 2026-12-19 · [GitHub](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.2-omo) · [官网](https://banhmimohanh.github.io/adaptive-multi-agent-v3.2-omo/) · 个人维护

**OpenCode 多智能体编排技能：按角色路由模型并校验交付**

一个安装到 OpenCode 的 skill，为主 agent 提供多智能体协作的可复用流程：任务分解并分配文件所有权、按角色与预算选择模型、以五因素 0–4 评分映射到五个推理努力档位、检查点式有界恢复，以及基于文件与测试结果的交付前校验。包含 35 个模块、可选 OpenCode 插件与本地 runtime 预览（JSON 计划、SQLite 检查点）。需 Python 3.12+ 与 OpenCode 环境；OMO 分发需单独安装且未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按角色与预算做模型选择的编排策略
- 五因素评分映射到五个推理努力档位
- 检查点分类错误并仅重试未完成部分
- 交付前基于文件/测试结果做证据校验

## 适用场景

- 为 coding agent 建立可审查的任务分解与验收流程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An OpenCode V2 skill for coordinating multiple AI agents.** Divide work into verifiable tasks, choose models by ro
> L13: Multi-step work is easier to review when each agent has a clear deliverable, file scope and acceptance check. This 
> L18: |Model selection|Use configured providers and choose a model suited to each role and the user's budget. Keep tempor

## 星数曲线

```mermaid
xychart-beta
    title "Banhmimohanh/adaptive-multi-agent-v3.2-omo 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-20 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7122a972c35a` · [字段定义](../../DATASET.md)*
