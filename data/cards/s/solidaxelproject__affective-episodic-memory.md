# solidaxelproject/affective-episodic-memory

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/solidaxelproject/affective-episodic-memory) · 个人维护

**为 AI agent 提供模拟人类记忆的情感情景记忆系统**

一个面向 LLM agent 的记忆系统研究项目：将经验按激活阈值写入情景记忆，通过语义与情绪关联检索（engram/arc 结构），在“睡眠”阶段做记忆巩固，召回时将情绪向量注入模型中间层。支持FSRS 强化、稳态衰减避免失控召回。附带 demo.py 可在无 GPU、无模型条件下以纯 numpy 复现 engram 机制；生产路径使用 spaCy 切分与 bge-m3 嵌入、llama.cpp 本地运行。项目同时记录作者用 Claude Code 迁移版本的经验与风险。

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

- engram/arc 结构的记忆存储：engram 去重共享、部分线索即可召回完整记忆
- 睡眠阶段记忆巩固与未召回记忆衰减、已召回记忆增强（FSRS）
- 召回时情绪向量注入模型中间层，情绪状态引发同质记忆召回并稳态衰减
- demo.py 无 GPU/无模型即可运行，生产版与演示共用同一核心文件

## 适用场景

- 为本地运行的 LLM agent 增加跨会话长期记忆
- 研究模拟人类记忆机制的 agent 记忆架构
- 观察记忆规模增长后 agent 的涌现行为

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: *A memory system for AI agents modeled on human memory. A memory returns with its* <ins>**functional**</ins> *emotio
> L79: ## Try it in 60 seconds
> L110: I set out to remedy this problem by attaching to the model a set of structures acting as the building blocks of hu

## 星数曲线

```mermaid
xychart-beta
    title "solidaxelproject/affective-episodic-memory 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `836b0b7f1dbf` · [字段定义](../../DATASET.md)*
