# yantrikos/yantrikdb-hermes-plugin

⭐ 104 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供自维护记忆的插件（YantrikDB 记忆后端）**

作为 NousResearch Hermes Agent 的记忆提供者插件，通过 pip 安装并以 in-process 方式运行，无独立服务器、无 token、无 GPU。核心机制包括时间上下文图与生命周期管理（consolidation/forget/think 维护通路）、矛盾追踪与冲突解决、带 why_retrieved 原因的可解释召回、gap→task→agenda 的自导向闭环，以及常驻规则文件、知识包挂载和多 agent 共享命名空间。默认嵌入模式，HTTP 后端可选用于 HA 集群。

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

- 可解释召回：每条结果附带 why_retrieved 评分原因
- 矛盾追踪（conflicts/resolve_conflict）与幂等写入去重
- 自导向记忆闭环：识别知识缺口并生成任务议程
- on_pre_compress 钩子在压缩前注入高显著性记忆

## 适用场景

- 让长期运行的编码 agent 在会话压缩后仍保留早期约束
- 多人共用一个 bot 时按用户隔离记忆命名空间
- 管理 24/7 常驻 agent 的定期记忆维护与清理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 98 --> 105
    line [99, 100, 101, 102, 103, 104, 104]
```

2026-12-03 99 → 2027-01-02 104（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `87866416fc2f` · [字段定义](../../DATASET.md)*
