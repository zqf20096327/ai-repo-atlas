# simplexai-labs/linger

⭐ 6,488 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护

**在消费级 PC/Mac 本地全量运行的个人信息 agent**

Linger 是一个开源的个人 agent 桌面应用，在用户本机运行本地模型，宣称 125B 模型可在 12 GB GPU 上通过自研 MoE 推理引擎 PolyStrata 运行（热门专家驻留 GPU，其余放 RAM/SSD）。功能包括：Model Autopilot 检测硬件并推荐安装模型；夜间将 Gmail/Outlook/Slack/日历等来源整理为个人 wiki 供各 agent 检索；主动式 Another Me 依事件时间线决定何时提醒，并通过每夜 Dreaming 重写决策规则实现隐式强化。本地推理不产生 token 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PolyStrata MoE 推理引擎：125B 模型在 12 GB GPU + 64 GB RAM 上运行
- Model Autopilot：检测 GPU/内存/带宽并推荐、安装模型
- 个人 wiki 记忆：夜间将邮件/聊天/会议整理为图谱页面，LoCoMo 基准 95%
- Another Me 主动提醒与每夜规则自改写（Dreaming）

## 适用场景

- 在本机上运行个人 AI 助理并保持数据不出设备
- 让 agent 团队协作处理邮件、日程与文档
- 在消费级 GPU 上运行大参数量本地模型

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L33: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 
> L103: Tell one agent, and every agent knows. Another Me reads back through your inbox, then each night files your mail, 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 7125
    line [117, 182, 251, 342, 397, 421, 454, 1396, 2820, 3337, 3796, 4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979, 6104, 6188, 6292, 6372, 6488, 6488]
```

2026-11-12 117 → 2026-12-11 6,488（+6,371）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `addbf4bfe21c` · [字段定义](../../DATASET.md)*
