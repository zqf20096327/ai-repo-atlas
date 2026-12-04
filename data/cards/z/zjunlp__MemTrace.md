# zjunlp/MemTrace

⭐ 92 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/zjunlp/MemTrace) · 组织维护 · 中文 README

**给开发者定位 LLM 记忆系统出错步骤的追踪与归因工具**

MemTrace 面向开发者，用于追踪并归因 LLM 记忆系统给出错误答案的原因。它用 smartcomment 工具包记录已有记忆系统的执行图（变量+操作），从失败案例反向回溯、定位最可能引入错误的关键操作并预测错误类型，再生成系统级诊断报告并基于归因反馈重写提示词做闭环优化。附带 MemTraceBench 基准（Long-Context/RAG/Mem0/EverMemOS 四类人工标注失败案例）。需 Python≥3.12 与 OpenAI 兼容 API 凭据，本地嵌入模型经 vLLM 服务化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- smartcomment 工具包记录既有记忆系统的操作-变量执行图
- 图结构自动归因：定位关键故障操作并预测错误类型
- MemTraceBench 基准覆盖 RAG/Mem0/EverMemOS/Long-Context 四类标注失败案例
- 闭环优化：依据归因反馈重写事实抽取、记忆更新与问答提示词

## 适用场景

- 排查记忆系统答错时是漏抽事实、错误覆盖还是检索偏了
- 对 RAG/Mem0 等记忆系统生成失败模式诊断报告
- 在 LoCoMo 上自动优化并评估 Mem0 的提示词配置

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: **MemTrace** helps developers understand why an LLM memory system gives a wrong answer. A memory system may read ma
> L36: - **smartcomment-based tracing** for recording execution graphs from existing memory systems.
> L37: - **MemTraceBench**, a benchmark of human-annotated failure cases from Long-Context, RAG, Mem0, and EverMemOS.

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/MemTrace 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-16", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 78 --> 93
    line [79, 82, 83, 86, 91, 92, 92]
```

2026-11-01 79 → 2026-12-04 92（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `756c207149b4` · [字段定义](../../DATASET.md)*
