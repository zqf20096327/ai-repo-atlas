# simplexai-labs/linger

⭐ 6,292 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护 · 中文 README

**完全本地运行的桌面个人 AI 代理，含记忆与主动提醒**

Linger 是在个人电脑上本地运行的桌面个人代理：内置 PolyStrata MoE 推理引擎，将模型高频专家保留在 GPU、其余放入 RAM/SSD，使 125B 模型在 12 GB 显卡加 64 GB 内存上运行；提供 Model Autopilot 检测硬件并推荐安装模型、夜间将 Gmail/Slack/日历等内容整理为可搜索的 wiki 记忆、主动式 Another Me 代理随事件跟进并通过每夜规则重写自我调整，以及 36 任务的个人代理基准评测。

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

- PolyStrata 引擎按专家热度分层存放于 GPU/RAM/SSD，降低本地运行对显存的要求
- Model Autopilot 检测 GPU/显存/内存/带宽并推荐、安装、验证模型
- 夜间将邮件、聊天、会议整理为个人 wiki 页面供所有代理检索
- Another Me 主动跟进事件，并通过每夜 Dreaming 重写决策规则

## 适用场景

- 在自己电脑上零 token 费用运行个人 AI 代理
- 让代理跨邮件、聊天、会议维护可搜索的个人记忆库
- 让代理主动跟进待办并在必要时提醒

## 场景标签

`模型评测` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L16:  Linger in 28.5 seconds: a metal laptop opens, sets up a local model and connects apps. Mail, chats and meetings be
> L33: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 6918
    line [30, 68, 117, 182, 251, 342, 397, 421, 454, 1396, 2820, 3337, 3796, 4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979, 6104, 6188, 6292, 6292]
```

2026-11-10 30 → 2026-12-08 6,292（+6,262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `5626dd22157e` · [字段定义](../../DATASET.md)*
