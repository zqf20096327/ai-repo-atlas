# aiming-lab/MetaClaw

⭐ 3,469 · Python · MIT · 推送 2026-06-07 · [GitHub](https://github.com/aiming-lab/MetaClaw) · [官网](https://arxiv.org/abs/2603.17187) · 组织维护 · 中文 README

**给个人 agent 接入的持续学习代理层：边对话边沉淀技能**

MetaClaw 以透明代理形式置于个人 agent（OpenClaw、CoPaw、IronClaw 等 8 种）与 OpenAI 兼容 LLM API 之间：每轮对话注入相关技能、会话结束自动总结为新技能，并可选启用基于 GRPO 的云端 LoRA 强化学习，权重更新调度在空闲/睡眠/日历会议窗口执行。支持跨会话长期记忆、三种运行模式（skills_only/rl/auto），无需本地 GPU。通过 pip 或 OpenClaw 一键插件安装，CLI 配置向导完成接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明代理拦截对话，每轮注入技能并自动总结新技能
- RL（GRPO）+ 智能调度：仅在空闲/睡眠/会议窗口更新权重
- 支持 OpenClaw/CoPaw/IronClaw/PicoClaw/ZeroClaw/NanoClaw/NemoClaw/Hermes 共 8 种 agent 自动接线
- 提供 /v1/messages Anthropic 兼容端点，无需 agent 侧改动

## 适用场景

- 让日常使用的个人 agent 从真实对话中持续积累技能
- 在不打扰使用的前提下对 agent 做云端 LoRA 强化学习
- 为 agent 增加跨会话长期记忆

## 场景标签

`Agent 记忆` `微调` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L53: Under the hood, it places your model behind a proxy that intercepts interactions from your personal agent (OpenClaw

## 星数曲线

```mermaid
xychart-beta
    title "aiming-lab/MetaClaw 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3466 --> 3476
    line [3470, 3472, 3474, 3475, 3474, 3475, 3473, 3471, 3472, 3471, 3469, 3470, 3472, 3471, 3467, 3468, 3469, 3468, 3469, 3469]
```

2026-11-25 3,470 → 2026-12-24 3,469（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 mid · 依据 README sha `cd16b4392f2d` · [字段定义](../../DATASET.md)*
