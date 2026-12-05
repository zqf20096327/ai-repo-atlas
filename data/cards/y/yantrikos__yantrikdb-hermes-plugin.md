# yantrikos/yantrikdb-hermes-plugin

⭐ 100 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**给 Hermes Agent 提供 Yna…自维护记忆的插件**

该仓库是 YantrikDB 作为 NousResearch/hermes-agent 记忆提供者的独立插件发行：去重规范化、矛盾追踪、可解释召回（why_retrieved）、自调优排序、知识缺口转任务队列的自主循环，以及防压缩丢失的 pre-compress 注入。v0.2.0 起默认内嵌模式，pip 安装即用，无需独立服务器、token 或 GPU；另提供 HTTP 后端支持 HA 集群。安装后经 `yantrikdb-hermes install` 注册到 Hermes 主目录。非 Hermes 用户可用同引擎的 MCP 版或纯 Python 版。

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

- 矛盾追踪与冲突解决（conflicts()/resolve_conflict()）
- 可解释召回：每条结果附带 why_retrieved 评分理由
- 自导向循环：知识缺口→任务→议程，v0.10.0 起默认开启
- 不可被 agent 自改的 standing rules 守护文件与签名知识包

## 适用场景

- 让长会话 coding agent 的约束不因上下文压缩丢失
- 多人共用一个 bot 时按 owner 隔离各自的记忆命名空间
- 24/7 常驻 agent 按节奏自动做记忆整理与清理
- 为 agent 挂载/卸载带签名的任务知识包

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein
> L25: hermes memory setup                   # → select "yantrikdb"

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 94 --> 101
    line [95, 96, 95, 96, 97, 98, 99, 100, 100]
```

2026-11-02 95 → 2026-12-05 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b2bffe7197fb` · [字段定义](../../DATASET.md)*
