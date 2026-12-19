# Banhmimohanh/adaptive-multi-agent-v3.1

⭐ 5 · Python · 推送 2026-12-16 · [GitHub](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1) · [官网](https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/) · 个人维护 · 中文 README

**给 OpenCode 用的多智能体编排 skill：任务拆分、角色选模与校验交付**

一个安装到 OpenCode 的 skill（SKILL.md 策略文件），指导主 agent 将多步工作拆为带验收标准的可验证任务，按角色与预算选择模型，用 0-4 五因素评分映射到五档推理努力级别，支持检查点恢复并只重试未完成部分，交付前对照文件或测试结果核验。安装脚本支持项目级与全局路径，附可选运行时插件与本地 JSON 计划执行预览，含基准脚本与 CI 校验；实际调度依赖宿主支持与用户权限。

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

- 按角色与预算选择模型，临时回退与偏好设置分离
- 五因素加权评分映射到五档自适应推理努力级别
- 有界恢复：检查点、错误分类、只重试未完成部分
- 本地 demo 无需模型调用，包校验与安装流程可基准测试

## 适用场景

- 在 OpenCode 中把复杂任务拆给多个 agent 并行执行
- 按预算为每个 agent 角色挑选合适模型
- 失败后从检查点恢复并只重试未完成部分
- 交付前用文件与测试证据核验 agent 产出

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An OpenCode V2 skill for coordinating multiple AI agents.** Divide work into verifiable tasks, choose models by ro
> L18: |Model selection|Use configured providers and choose a model suited to each role and the user's budget. Keep tempor
> L45: See the official OpenCode skill guide for discovery and permissions.

## 星数曲线

```mermaid
xychart-beta
    title "Banhmimohanh/adaptive-multi-agent-v3.1 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-19 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6623eba278e7` · [字段定义](../../DATASET.md)*
