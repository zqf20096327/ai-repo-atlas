# simplexai-labs/linger

⭐ 5,979 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护

**在消费级 PC/Mac 本地全量运行的个人 AI 代理**

Linger 是一个开源个人代理，核心是在本地硬件上运行大模型：自带 MoE 推理引擎 PolyStrata，将高频专家放 GPU、其余放 RAM/SSD，使 125B 模型可在 12 GB 显卡加 64 GB 内存上运行，本地推理无 token 费用。代理能力包括读取邮件/Slack/日历生成 wiki 记忆页、主动跟进事项的 Another Me（夜间根据反馈改写决策规则）、多代理团队协作（team.md）、浏览器与桌面操作、语音转录。安装器检测硬件后推荐并安装模型；桌面应用目前处于 Beta，提供 Windows/macOS/Linux 安装包，另有服务器、Docker 与源码方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PolyStrata 引擎按专家热度分层放置，125B 模型跑在 12 GB GPU + 64 GB RAM
- Model Autopilot：检测硬件后自动推荐、安装并验证最佳本地模型
- 夜间将邮件/聊天/会议整理为个人 wiki，供所有代理检索
- Another Me 主动代理：夜间读取消息反馈改写决策规则

## 适用场景

- 在无云账单的前提下让代理读写邮件、日历与 Slack 并跟进任务
- 让代理团队在后台协作完成长任务而自己继续对话
- 用本地代理做会议记录、转录与后续事项分发
- 在消费级 GPU 笔记本上离线运行个人 AI 助手

## 场景标签

`AI 助手` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L20: - **A loyal AI sidekick.** It remembers what matters, proactively gets things done, and keeps your data on your dev
> L120: - **Bring your own runtime:** Claude Code, Codex or Pi, on your GPU or your subscription. Each runs as it always d

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 6573
    line [30, 68, 117, 182, 251, 342, 397, 421, 454, 1396, 2820, 3337, 3796, 4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979]
```

2026-11-10 30 → 2026-12-04 5,979（+5,949）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ff7d537d8486` · [字段定义](../../DATASET.md)*
