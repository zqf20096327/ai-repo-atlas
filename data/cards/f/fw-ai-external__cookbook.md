# fw-ai-external/cookbook

⭐ 252 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/fw-ai-external/cookbook) · [官网](https://fireworks.ai/docs) · 组织维护

**面向开发者的 Fireworks 训练配方库与 AI agent 技能集**

Fireworks 官方 cookbook：提供 GRPO/IGPO/PPO、DPO/ORPO、SFT、蒸馏与嵌入微调的训练循环示例与工具函数，通过 PyPI 包 fireworks-training-cookbook 或源码 checkout 使用。同时以 Agent Skills Markdown 形式封装 research/configure/debug/migrate-tinker 四类工作流，可装入 Claude Code、Cursor、Codex 等兼容 agent，按渐进式披露加载工作流指引；技能涉及花费或资源变更前需用户批准。另有 case-studies 与 HealthBench 评测导出内容，与 PyPI 训练包相互独立。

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

- 覆盖 RL、偏好优化、SFT、蒸馏与嵌入微调的训练循环配方
- 提供 research/configure/debug/migrate-tinker 四种 agent 技能工作流
- 支持 Claude Code 插件、Cursor、Codex 三条已验证安装路径
- HealthBench Professional 评测可导出带 logprobs 的轨迹用于 RL

## 适用场景

- 在 Fireworks 上微调或后训练模型时查找可运行的训练循环
- 让 AI agent 帮助配置、监控或诊断 Fireworks 训练任务
- 把 Tinker SDK 的训练循环迁移到 Fireworks 原生接口

## 场景标签

`微调` `强化学习` `模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L7: Training loops and worked examples for RL (GRPO, IGPO, SAO/PPO), preference
> L37: These skills bring Fireworks training know-how into compatible AI agents through

## 星数曲线

```mermaid
xychart-beta
    title "fw-ai-external/cookbook 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 240 --> 253
    line [241, 242, 243, 244, 245, 247, 248, 249, 251, 252, 252]
```

2026-11-12 241 → 2026-12-11 252（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `49b8c2a75ca8` · [字段定义](../../DATASET.md)*
