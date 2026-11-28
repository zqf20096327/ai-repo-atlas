# yantrikos/yantrikdb-hermes-plugin

⭐ 97 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供自维护记忆的插件：去重、冲突追踪、可解释召回**

YantrikDB 作为 Hermes Agent 的记忆 provider，以独立插件形式分发（上游不再合并新 memory provider，作者自行维护版本与 CI）。内嵌模式默认运行，无需服务器、token 或 GPU；提供时间上下文图、生命周期管理（consolidation/forget）、矛盾追踪与 resolve、带 why_retrieved 的可解释召回、recall 基准测试（recall@k/MRR）与自调优排序。另有 owner scoping、知识包挂载、舰队视图、standing rules 文件等面向多用户/多 agent 部署的机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 矛盾追踪（conflicts() + resolve_conflict()）与逐结果 why_retrieved 可解释召回
- 内嵌模式默认，pip 安装即用，无服务器/token/GPU
- 自导向记忆循环：知识缺口→任务→议程→闭环，默认开启
- recall@k/MRR/answer-containment 可复现基准，CI 守护

## 适用场景

- 让长会话 Hermes agent 在压缩后保留早期约束
- 多平台/多人共用一个 agent 时按用户隔离记忆命名空间
- 24/7 常驻 agent 按节奏自动整理与清理记忆
- 通过知识包为 agent 临时挂载领域知识与规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-28"]
    y-axis "stars" 94 --> 98
    line [96, 95, 96, 95, 96, 97, 97]
```

2026-10-26 96 → 2026-11-28 97（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `bb622c99996f` · [字段定义](../../DATASET.md)*
