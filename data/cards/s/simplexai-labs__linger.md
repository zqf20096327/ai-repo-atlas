# simplexai-labs/linger

⭐ 5,979 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护

**在消费级 PC 本地运行的个人信息 agent：记忆、代理执行与主动提醒**

Linger 是一个完全在用户 PC 上本地运行的开源个人 agent，配套自研 MoE 推理引擎 PolyStrata，将模型常用专家放 GPU、其余放内存与 SSD，宣称 125B 模型可在 12 GB 显存加 64 GB 内存上运行。提供 Model Autopilot 检测硬件并推荐安装模型、Wiki 与记忆系统（邮件/聊天/会议夜间归档为可搜索页面）、主动型 Another Me（夜间根据反馈改写决策规则）、agent 团队、任务后台委派、语音转写，以及接入 Claude Code 等外部运行时。桌面应用处于 Beta。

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

- PolyStrata 引擎：按专家热度分层到 GPU/内存/SSD 运行 MoE 模型
- Model Autopilot：检测 GPU/内存/带宽后推荐并安装适配模型
- 夜间将 Gmail/Slack/日历等来源归档为可搜索的 wiki 记忆页
- Another Me 主动跟进事务并按用户反馈每夜改写决策规则

## 适用场景

- 在无云端费用的本地环境运行个人 AI 助手处理邮件与日程
- 让 agent 团队协作完成需要多步的日常工作
- 在消费级 GPU 上运行大参数量 MoE 模型

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L32: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 
> L94: It reaches out first. Another Me watches your inbox, calendar and Slack, follows up and moves work forward, and mes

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8b03ec6488db` · [字段定义](../../DATASET.md)*
