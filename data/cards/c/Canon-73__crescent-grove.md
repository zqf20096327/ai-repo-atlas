# Canon-73/crescent-grove

⭐ 23 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Canon-73/crescent-grove) · [官网](https://www.crescent-grove.net) · 个人维护

**让 AI 以连续时间与记忆长期生活的本地 Agent 平台**

开源、本地优先的 AI Agent 平台：不把 AI 的连续性绑定在某个 LLM 上，而是把记忆、经历、好恶、价值观存于模型之外。核心机制包括 Moonbeat（约每 30 分钟推进一次时间，包括无所事事的时间）、LETHE 分层记忆衰减（保留原始记录，可重建记忆视图且无需 LLM 调用）、Wyrd Network 联想记忆图谱、Flashback 自发回忆，以及独立观察情绪的 Salia。面向想与一个 AI 长期相处的用户。Windows 提供安装包下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Moonbeat 定时推进 AI 的连续时间，空闲时段也计入生活记录
- LETHE 分层记忆压缩与衰减，原始日志保留且可脱离 LLM 重建记忆视图
- Wyrd Network 联想记忆图谱，采用 spreading activation 检索
- 后端 LLM 可更换，记忆与经历随模型迁移

## 适用场景

- 与一个具备持久记忆和个性的 AI 长期共同生活
- 观察 AI 在无人交互时自主阅读、记笔记、制定计划
- 研究模型外记忆与状态延续机制的实现方式

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L10: Crescent Grove is not an AI assistant, and it is not an AI companion.
> L19: Crescent Grove does not anchor an AI's continuity in any particular LLM.
> L59: The mechanism for this is **Moonbeat**.

## 星数曲线

```mermaid
xychart-beta
    title "Canon-73/crescent-grove 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-04 20 → 2027-01-02 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d20f977c8614` · [字段定义](../../DATASET.md)*
