# fw-ai-external/cookbook

⭐ 260 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/fw-ai-external/cookbook) · [官网](https://fireworks.ai/docs) · 组织维护

**面向 Fireworks 平台的生成式 AI 训练配方与技能集**

提供在 Fireworks 上进行强化学习（GRPO、IGPO、SAO/PPO）、偏好优化（DPO、ORPO）、SFT、蒸馏与嵌入微调的训练循环和示例，每个配方一个文件可 fork 修改。以 PyPI 包发布，也可从源码检出运行。另附一组面向 AI Agent 的技能（research/configure/debug/migrate-tinker），以 Markdown 形式装入 Claude Code、Cursor、Codex 等 agent，用于规划、监控与诊断训练任务；firectl 的安全守卫激活时部分变更命令需在终端手动执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 GRPO/IGPO/SAO/PPO、DPO/ORPO、SFT、蒸馏与嵌入微调的训练配方
- 提供 research/configure/debug/migrate-tinker 四类 agent 技能工作流
- 技能以可移植 Agent Skills Markdown 编写，兼容多种 agent
- 含 HealthBench Professional 评测管线，导出经验证的 RL 轨迹

## 适用场景

- 在 Fireworks Training API 上跑 SFT/DPO/RL 训练循环
- 让 AI agent 帮我规划、监控和调试训练任务
- 把 Tinker SDK 的训练循环迁移到 Fireworks 原生客户端
- 用案例研究的 notebook 学习检索增强与 agent 应用搭建

## 场景标签

`微调` `强化学习` `模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L7: Training loops and worked examples for RL (GRPO, IGPO, SAO/PPO), preference
> L37: These skills bring Fireworks training know-how into compatible AI agents through
> L46: |Configure|Turns a training goal into an executable plan for SFT, DPO, ORPO, RL, or distillation on serverless or d

## 星数曲线

```mermaid
xychart-beta
    title "fw-ai-external/cookbook 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 247 --> 262
    line [248, 249, 251, 252, 253, 254, 255, 257, 258, 260, 261, 260, 260]
```

2026-12-03 248 → 2027-01-02 260（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2c30fb87856` · [字段定义](../../DATASET.md)*
