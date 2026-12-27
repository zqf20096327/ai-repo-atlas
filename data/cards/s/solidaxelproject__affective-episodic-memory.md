# solidaxelproject/affective-episodic-memory

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/solidaxelproject/affective-episodic-memory) · 个人维护

**为 AI agent 提供模拟人类记忆的情感情景记忆系统**

给 LLM agent 附加一套类人记忆结构：经验超阈值写入，按语义与情绪索引为 engram 与弧；回忆时情绪向量注入模型层，睡眠阶段做巩固，FSRS 强化弧，未召回记忆衰减；还提供快于常规文本通道的上下文再注入机制。定位为探索性研究项目，作者记录了检索失败时的虚构等行为并主张区分 confabulation 与 hallucination。快速体验仅需 git clone 加 numpy，运行 demo.py，无 GPU 要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以 engram 与弧存储，共享片段去重，部分线索可召回整段记忆
- 召回时情绪向量注入模型中间层，情绪状态按一致性唤起记忆并趋向稳态
- FSRS 弧强化与睡眠式巩固，未召回记忆随时间衰减
- 60 秒 demo 无 GPU、无模型、无数据依赖

## 适用场景

- 为本地 LLM agent 增加跨会话的长期记忆能力
- 研究情绪状态对记忆检索的影响机制
- 观察记忆规模增大后 agent 的涌现行为

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: *A memory system for AI agents modeled on human memory. A memory returns with its* <ins>**functional**</ins> *emotio
> L110: I set out to remedy this problem by attaching to the model a set of structures acting as the building blocks of hu
> L144: The distinction also points to the cure. Hallucination cannot be fixed by architecture, confabulation can: the mod

## 星数曲线

```mermaid
xychart-beta
    title "solidaxelproject/affective-episodic-memory 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3da4c190bb63` · [字段定义](../../DATASET.md)*
