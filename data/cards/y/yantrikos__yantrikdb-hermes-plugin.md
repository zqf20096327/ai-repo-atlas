# yantrikos/yantrikdb-hermes-plugin

⭐ 102 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供 YantrikDB 自维护记忆的插件**

作为 NousResearch Hermes Agent 的记忆提供者插件分发（官方推荐以独立 pip 插件形式安装，不合入上游）。v0.2.0 起默认内嵌模式：pip 安装即可运行，无需独立服务器、token 或 GPU。核心机制包括时间上下文图与生命周期管理（consolidation/forget/think 维护）、矛盾追踪与解析、带 why_retrieved 理由的可解释召回、可复现召回基准（recall@k/MRR）、自调优排序，以及自定向循环（缺口→任务→议程）。支持 owner 隔离、共享命名空间、舰队视图、签名知识包挂载和规则文件护栏。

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

- pip 安装即用的内嵌模式，无服务器/token/GPU（v0.2.0+）
- 矛盾追踪 conflicts()/resolve_conflict() 与可解释召回 why_retrieved
- 自定向循环：记忆自行发现缺口、排队任务并交付议程（v0.8+）
- 签名知识包挂载/卸载与不可被 agent 修改的规则护栏文件

## 适用场景

- 让 Hermes Agent 长期会话中保留早期约束不被压缩丢失
- 多人共享同一 agent 时按 owner 隔离各自记忆
- 7x24 运行的常驻 agent 按节奏自动执行记忆维护
- 以可复现基准验证 agent 记忆召回质量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-18"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 100, 101, 102, 102]
```

2026-11-19 97 → 2026-12-18 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `473507f1ee42` · [字段定义](../../DATASET.md)*
