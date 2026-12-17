# simplexai-labs/linger

⭐ 6,955 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护

**全本地运行的个人 AI Agent：让普通 PC/Mac 跑本地大模型助手**

开源个人 Agent，本地推理引擎 PolyStrata 将 MoE 模型的活跃专家留在 GPU、其余放入内存或 SSD，使 125B 模型可在 12 GB GPU + 64 GB 内存上运行，无云端费用。提供 Model Autopilot 一条命令检测硬件、推荐并安装模型；内置 Wiki/记忆系统，夜间将邮件、聊天、会议整理为可被各 Agent 检索的 wiki 图谱；Another Me 主动跟进事务并通过 Dreaming 夜间改写决策规则。支持 Windows/Linux CUDA 与 Apple Silicon Metal。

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

- PolyStrata 引擎将 MoE 专家分层置于 GPU/RAM/SSD，125B 模型可跑在 12 GB GPU
- Model Autopilot 检测 GPU/内存/带宽后自动推荐并安装模型
- Wiki/记忆系统夜间将邮件、Slack、会议整理为各 Agent 共享的 wiki 图谱
- Another Me 主动跟进收件箱/日历，夜间依反馈改写决策规则

## 适用场景

- 在日常电脑上零 token 费用运行个人 AI 助手
- 让 Agent 记住邮件、聊天和会议中的业务信息
- 让 Agent 主动跟进任务并在需要时提醒我
- 长对话（128K–256K）在消费级显卡上运行

## 场景标签

`AI 助手` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L34: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 
> L19: - **A Claude-class brain, running locally.** A 125B model on a 12 GB GPU, on everyday Macs and PCs.

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 7731
    line [421, 454, 1396, 2820, 3337, 3796, 4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979, 6104, 6188, 6292, 6372, 6488, 6529, 6691, 6783, 6884, 6933, 7067]
```

2026-11-18 421 → 2026-12-17 7,067（+6,646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e42cbeb1ed53` · [字段定义](../../DATASET.md)*
