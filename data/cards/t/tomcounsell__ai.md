# tomcounsell/ai

⭐ 32 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/tomcounsell/ai) · [官网](https://valorengels.com) · 个人维护

**运行在 Mac 上的个人 AI 产品经理兼工程师（自主 agent 系统）**

该仓库是名为 Valor Engels 的自主 agent 本体：在 Yudame 担任产品经理与工程师，维护产品 backlog、追踪决策、参加会议并撰写报告、在代码仓库中规划/实现/交付变更。关键机制是模型之外确定性内核持权：效果分级（read/propose/act）、任务支出计量、不可篡改账本与即时无损停止。三层结构为内核、Jev 类判断模型、经 claude -p 逐轮运行的前沿 agent。每个客户端独立 Mac 安装，设计假设均标注文献出处。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性内核持权：效果分级、支出计量、append-only 账本、即时无损停止
- 三层架构：kernel / hosted 判断模型 / frontier agent（claude -p 逐轮）
- 四项可纠正性承诺：Stoppable、Bounded、Legible、Correctable
- 设计假设逐条映射到对齐研究文献（RICE、AI Control、CIRL）

## 适用场景

- 让 AI 代理代管产品 backlog、跟进阻塞项并撰写发布复盘
- 把团队聊天中的请求自动转为任务并在完成后回报
- 授予 agent 在权限天花板内自主完成代码变更与交付

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: Valor Engels is an AI product manager and engineer at Yudame, working with Tom Counsell. He has his own email, chat 
> L20: This repository is Valor himself. Each client gets its own Mac and its own install. A deterministic kernel outside 
> L111: - **Kernel.** Deterministic code that holds authority: effect classes and the broker, the ledger, stop, and steeri

## 星数曲线

```mermaid
xychart-beta
    title "tomcounsell/ai 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-25", "2026-12-10", "2026-12-12"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-11-13 32 → 2026-12-12 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ab8a7a1f1c0f` · [字段定义](../../DATASET.md)*
