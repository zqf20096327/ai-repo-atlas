# yantrikos/yantrikdb-hermes-plugin

⭐ 98 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供 YantrikDB 记忆后端的插件**

将 YantrikDB 引擎以记忆提供者形式接入 NousResearch/hermes-agent：对记忆做去重规范化、矛盾追踪、自调优排序、主动清理，召回结果附带 why_retrieved 解释。v0.2.0 起默认进程内嵌入运行，pip 安装即可，无需独立服务器、token 或 GPU；亦提供面向 HA 集群的 HTTP 后端。按 Hermes 维护者建议以独立插件分发，用户通过 pip 安装后注册到 Hermes 主目录。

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

- 可解释召回：每个结果附带 why_retrieved 评分理由
- 矛盾追踪 conflicts() 与生命周期管理（consolidation/forget/think 维护环节）
- on_pre_compress 钩子在上下文压缩前注入高显著度记忆
- 自导循环：识别知识缺口并生成任务议程（v0.8+，默认开启）

## 适用场景

- 为 Hermes 长会话 agent 保留早期约束不被压缩丢弃
- 多人共用一个 bot 时按所有者隔离记忆命名空间
- 7x24 运行的常驻 agent 按节奏自动做记忆整理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-29", "2026-11-30"]
    y-axis "stars" 94 --> 99
    line [95, 96, 95, 96, 97, 98, 98]
```

2026-10-28 95 → 2026-11-30 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `751a521687d6` · [字段定义](../../DATASET.md)*
