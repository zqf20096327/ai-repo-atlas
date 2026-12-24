# simplexai-labs/linger

⭐ 6,989 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护 · 中文 README

**完全运行在个人电脑上的本地个人 Agent 桌面应用**

开源本地个人 Agent：内置 MoE 推理引擎 PolyStrata，将模型高频专家留在 GPU、其余放入 RAM/SSD，使 125B 级模型在 12 GB GPU + 64 GB RAM 上运行；安装时检测 GPU/内存/带宽并推荐匹配模型（Model Autopilot）。功能包括跨 Gmail/Outlook/Slack/日历的夜间知识库整理（wiki 记忆）、主动触达用户的 Another Me 代理、夜间规则自学习（Dreaming），以及 36 项日常任务的本地 Agent 基准。面向使用消费级 Mac/PC 的终端用户，本地推理无 token 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PolyStrata MoE 推理引擎：专家分级驻留 GPU/RAM/SSD，支持 BasinKV 长上下文 KV 卸载
- Model Autopilot：检测硬件并自动推荐、安装、验证模型
- 邮件/聊天/会议夜间整理为个人 wiki，全 Agent 共享检索
- Another Me 主动代理与夜间规则自学习（无需重训练）

## 适用场景

- 在消费级显卡笔记本上本地运行个人 AI 助理
- 让 Agent 自动整理邮箱、聊天与会议记录为知识库
- 让 Agent 主动跟进收件箱与日程中的待办事项

## 场景标签

`知识库管理` `推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L34: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 
> L104: Tell one agent, and every agent knows. Another Me reads back through your inbox, then each night files your mail, 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3909 --> 7354
    line [4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979, 6104, 6188, 6292, 6372, 6488, 6529, 6691, 6783, 6884, 6933, 7067, 6955, 6995, 7019, 7039, 6939, 6964, 6989]
```

2026-11-25 4,196 → 2026-12-24 6,989（+2,793）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6fe807e52285` · [字段定义](../../DATASET.md)*
