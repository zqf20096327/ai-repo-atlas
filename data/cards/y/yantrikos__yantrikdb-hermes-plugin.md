# yantrikos/yantrikdb-hermes-plugin

⭐ 103 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供自维护记忆的插件**

将 YantrikDB 引擎作为 Hermes Agent 的记忆 provider 以独立插件分发：内嵌模式默认（pip 安装即用，无独立服务器），提供记忆规范去重、矛盾追踪与解决、带 why_retrieved 解释的召回、时序上下文图与生命周期管理（提升/降级/取代）、自调优召回强化，以及 gap→task→agenda 的自导向循环。通过 on_pre_compress 钩子在压缩前注入高显著度记忆以保留长期约束。支持 owner 命名空间隔离、共享群组空间、签名知识包挂载、舰队视图与 HTTP 后端集群部署；工具面分 core/full 两档控制每轮 token 开销。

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

- 可复现召回基准（recall@k / MRR / answer-containment）由 CI 守护
- 矛盾追踪 conflicts()/resolve_conflict() 与逐条结果的 why_retrieved 解释
- 自导向循环：记忆自行发现知识缺口、排队任务并交付议程（可配置关闭）
- 签名知识包挂载/卸载，嵌入空间不匹配时拒绝挂载

## 适用场景

- 为长期运行的 Hermes 编码 agent 保留跨轮次的约束不被压缩丢弃
- 多人共用一个 agent（群聊/家庭 bot）时按 owner 隔离记忆命名空间
- 运行多 agent 舰队并共享显式写入的记忆
- 以可挂载知识包为特定任务临时注入专业知识与规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L16: This repository **is** the canonical distribution. Per Hermes maintainer guidance, new memory providers aren't bein

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-19", "2026-12-26"]
    y-axis "stars" 96 --> 104
    line [97, 98, 99, 100, 101, 102, 103, 103]
```

2026-11-27 97 → 2026-12-26 103（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4ed626762c3b` · [字段定义](../../DATASET.md)*
