# simplexai-labs/linger

⭐ 6,933 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/simplexai-labs/linger) · [官网](https://heylinger.com) · 组织维护

**完全本地运行的个人 AI 代理，面向日常 PC/Mac 用户**

Linger 是一个开源个人代理，其核心是本地推理引擎 PolyStrata：将 MoE 模型的活跃专家保留在 GPU、其余放在 RAM/SSD，使 125B 模型可在 12 GB 显存的消费级显卡上运行，无需云端调用与 token 费用。功能包括按硬件检测自动推荐并安装模型的 Model Autopilot、多代理团队协作、把邮件/聊天/会议夜间整理为个人 wiki 的共享记忆（LoCoMo 95%）、以及主动跟进任务并通过夜间 Dreaming 重写决策规则自改进的 Another Me。提供 Windows/Linux/Apple Silicon 支持，桌面应用内可从模型库安装模型。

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

- PolyStrata MoE 推理引擎：125B 模型运行在 12 GB GPU + 64 GB RAM
- Model Autopilot 检测 GPU/VRAM/RAM 自动推荐并安装模型，支持 Hugging Face 与 ModelScope 下载源
- 夜间将 Gmail/Outlook/Slack/日历等来源整理为可搜索的个人 wiki 图
- Another Me 主动跟进事件并通过 Dreaming 夜间重写决策规则

## 适用场景

- 在消费级笔记本上本地运行个人 AI 助手，数据不离开本机
- 让代理团队处理邮件、日历与聊天中的跟进事项
- 跨代理共享业务记忆，检索客户与项目信息
- 用低显存显卡运行 128K–256K 长上下文对话

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3:  Linger is an open-source personal agent with a Claude-class brain running locally on your PC.
> L18: - **A Claude-class brain, running locally.** A 125B model on a 12 GB GPU, on everyday Macs and PCs.
> L33: Efficient AI model–harness co-design brings a full local agent to consumer Macs and PCs. Our MoE inference engine, 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/linger 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 7586
    line [397, 421, 454, 1396, 2820, 3337, 3796, 4196, 4675, 4871, 5101, 5251, 5419, 5628, 5821, 5979, 6104, 6188, 6292, 6372, 6488, 6529, 6691, 6783, 6884, 6933]
```

2026-11-17 397 → 2026-12-16 6,933（+6,536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b59432321383` · [字段定义](../../DATASET.md)*
