# N1nEmAn/sapper-v2

⭐ 3,169 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/N1nEmAn/sapper-v2) · [官网](https://github.com/N1nEmAn/nvwabase) · 个人维护 · 中文 README

**给安全测试团队的多智能体渗透测试编排框架**

sapper-v2 是一个多智能体编排框架（orchestration harness），用于授权渗透测试与 CTF 攻防场景：一个指挥官 agent 读板决策与分派，将军与士兵 agent 在 tmux 窗格中并行执行攻击，看门狗脚本负责重启崩溃的指挥官、轮换 key 与收尾。知识与事实沉淀在分层的 fact-intent 图（title/summary/evidence 三层）中。不绑定特定模型或 CLI，agent、模型、角色构成均可替换；自带 426 行指挥官条令（doctrine），并声明机制可迁移到办公、科研等其他长时程协作场景。仅限授权安全测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色分工的 agent 军团：指挥官/将军/侦察兵/士兵/信号员
- 不绑定模型与 CLI：agent、模型、角色均可替换
- 分层 fact-intent 图作为外部化历史记忆
- 经济机制：指挥层与执行层使用不同档位模型分层消耗 token

## 适用场景

- 参加 CTF 攻防竞赛并全程无人值守跑完赛题
- 在授权范围内执行渗透测试任务
- 基于 Nüwa 基座 fork 出办公/科研等长时程多智能体协作场景

## 场景标签

`多智能体` `网络安全` `编码 Agent` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L37: **sapper is a multi-agent orchestration harness, not a single agent.** It does
> L43: |**Agent CLI**|`nuwa spawn --agent <cmd>` or env var|Claude Code / Codex / Code Buddy / DeepSeek / any interactive 

## 星数曲线

```mermaid
xychart-beta
    title "N1nEmAn/sapper-v2 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2590 --> 3221
    line [2642, 2662, 2680, 2688, 2699, 2773, 2827, 2855, 2881, 2905, 2927, 2953, 2979, 2996, 3011, 3016, 3037, 3053, 3059, 3099, 3108, 3120, 3139, 3148, 3159, 3169]
```

2026-11-26 2,642 → 2026-12-25 3,169（+527）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `584981d0441d` · [字段定义](../../DATASET.md)*
