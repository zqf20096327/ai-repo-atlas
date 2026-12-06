# razzant/ouroboros

⭐ 1,759 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/razzant/ouroboros) · [官网](https://ouroboros-agent.ai/) · 组织维护

**通用自主 AI agent 桌面应用：跨任务持久记忆与自我改写**

一个开源通用 AI agent，以桌面应用或无头 CLI 运行：身份、持久记忆与历史跨任务和重启延续，可对外部项目工作、协调专家 agent 群，并能改写自身代码、架构、提示词与依赖。运行时仓库与记忆留在本地，推理可接远程 provider API 或本地 GGUF 模型；默认无遥测，内置消费限额（总 $200/单任务 $50/后台意识每日 $15），并捆绑 Claudexor 作为本地执行层用于委托编码与托管评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用（macOS/Windows/Linux 多格式安装包）与无头 CLI 双运行形态
- 推理可配置远程 provider API 或本地 GGUF 模型
- 可改写自身代码、架构、提示词、工具与依赖的评审式演化流程
- 默认无遥测，内置三层消费限额

## 适用场景

- 让一个跨会话保持记忆与身份的 agent 持续处理外部项目
- 本地运行 agent（GGUF 模型）且不外发遥测数据
- 用后台意识模式与预算限制控制长期自主任务开销

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: Ouroboros is an open-source, general-purpose AI agent whose identity, durable memory, and history continue across t
> L20: It runs as a native desktop app or through a headless CLI. The runtime keeps its repository, durable memory, histor
> L81: To run tasks, choose a connected Codex account as the Main model source, configure a supported remote provider API 

## 星数曲线

```mermaid
xychart-beta
    title "razzant/ouroboros 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1565 --> 1777
    line [1582, 1620, 1631, 1632, 1636, 1651, 1659, 1669, 1673, 1677, 1684, 1687, 1689, 1694, 1699, 1703, 1707, 1717, 1727, 1736, 1738, 1739, 1743, 1756, 1760, 1759]
```

2026-11-06 1,582 → 2026-12-06 1,759（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `dd48adf5c1d7` · [字段定义](../../DATASET.md)*
