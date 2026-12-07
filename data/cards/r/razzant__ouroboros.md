# razzant/ouroboros

⭐ 1,765 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/razzant/ouroboros) · [官网](https://ouroboros-agent.ai/) · 个人维护

**跨任务持续记忆的通用自主 AI 桌面代理**

一个开源通用 AI 代理，其身份、持久记忆与历史跨任务和重启延续；可在外部项目上工作、协调多个专家代理的群体，并重写自身运行的实现（代码、架构、提示词、工具、依赖）。以原生桌面应用或 headless CLI 运行，运行时数据保存在本机，模型推理可配置远程 API 或本地 GGUF 模型。默认不发送遥测，内置消费限额（总 $200 / 单任务 $50 / 后台意识每 24h $15）。提供 macOS/Windows/Linux 安装包与 Android（实验性）指南，MIT 许可，附技术报告。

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

- 持久身份、记忆与历史跨任务和重启延续，可重写自身实现
- 桌面应用与 CLI 双形态，本地数据不出机器，默认零遥测
- 本地 GGUF 模型或远程 provider API 两种推理来源
- 内置支出限额与首次运行向导（模型、权限、预算、技能）

## 适用场景

- 在本地机器上运行有持久记忆的通用代理执行开发任务
- 协调专家代理群体处理外部项目并保留历史
- 用本地 GGUF 模型离线运行代理，避免数据外发

## 场景标签

`多智能体` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: Ouroboros is an open-source, general-purpose AI agent whose identity, durable memory, and history continue across t
> L20: It runs as a native desktop app or through a headless CLI. The runtime keeps its repository, durable memory, histor
> L81: To run tasks, choose a connected Codex account as the Main model source, configure a supported remote provider API 

## 星数曲线

```mermaid
xychart-beta
    title "razzant/ouroboros 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1564 --> 1783
    line [1582, 1620, 1631, 1632, 1636, 1651, 1659, 1669, 1673, 1677, 1684, 1687, 1689, 1694, 1699, 1703, 1707, 1717, 1727, 1736, 1738, 1739, 1743, 1756, 1760, 1759, 1765]
```

2026-11-07 1,582 → 2026-12-07 1,765（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ab3e81a9f86a` · [字段定义](../../DATASET.md)*
