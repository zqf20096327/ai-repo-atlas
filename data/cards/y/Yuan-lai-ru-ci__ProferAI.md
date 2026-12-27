# Yuan-lai-ru-ci/ProferAI

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Yuan-lai-ru-ci/ProferAI) · [官网](https://profer.cn/) · 组织维护 · 中文 README

**本地优先的 AI Agent 桌面应用：多步任务执行与子 Agent 协作**

基于 Claude Agent SDK 与 Pi Agent SDK 双运行时的 Electron 桌面应用，区分 Chat 与 Agent 两种模式；Agent 模式执行多步任务（编码、文件操作、研究综合、数据管道），支持并行子 Agent 会话与定时调度自动化。默认本地运行，工作区与会话存储在本机，可用自有模型账户。提供 macOS/Windows 安装包；远程执行需另装 headless Core。内建团队工作区运行时已于 2026-10-11 退役。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chat/Agent 双模式，Agent 模式执行多步任务并以任务图记录依赖
- 并行子 Agent 会话，父任务分发、共享项目目录运行
- 日/周/月/间隔定时调度，含运行记录与忙时重试
- Android 原生应用经局域网或 VPN 触发桌面 Agent，无云中继

## 适用场景

- 让 Agent 重构代码库、审计依赖并生成升级方案
- 并行分派安全扫描、性能分析、架构提取等子任务
- 定时汇总 Git/Jira 数据生成团队周报
- 手机远程触发桌面 Agent 并查看执行结果

## 场景标签

`AI 助手` `编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Built for people who need AI to *do* things, not just chat. Profer runs autonomous agents locally—planning multi-ste
> L26: Built on dual runtimes (Claude Agent SDK + Pi Agent SDK), Profer provides local session records, configurable permi
> L140: Profer is a **local-first Electron app**: the desktop runs local tasks directly, while an independent Core runs ta

## 星数曲线

```mermaid
xychart-beta
    title "Yuan-lai-ru-ci/ProferAI 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `19cc0b1d3591` · [字段定义](../../DATASET.md)*
