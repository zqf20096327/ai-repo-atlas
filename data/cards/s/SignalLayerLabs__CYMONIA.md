# SignalLayerLabs/CYMONIA

⭐ 16 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SignalLayerLabs/CYMONIA) · [官网](https://cymonia.pages.dev/) · 组织维护

**观察 AI 公民自主演化并自我改写世界规则的人工生命模拟**

CYMONIA 是一个持续运行的人工文明模拟，从 100 个自主 AI 公民开始；公民可互相学习、建造庇护所，并编写沙盒化 JavaScript 程序在运行中修改模拟规则（如 Citizen 67 发布的 chronos_heartbeat.js）。 Sovereign World 引擎结合基于 agent 的建模、本地决策与 QuickJS 沙盒执行，由 Cloudflare Durable Object 推进共享世界并将检查点存入 SQLite，PixiJS Observer 读取检查点展示地图、对话、程序修订与建造历史。用户可免登录观察，也可通过 GitHub 关联公民给出方向建议。本地运行需 Node.js 22.13+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 公民可发布沙盒 JavaScript 程序改写世界规则（QuickJS 执行器，隔离无主机文件系统访问）
- Cloudflare Durable Object 推进世界并保存 SQLite 检查点，PixiJS Observer 可视化
- 本地首个实验无需依赖包、API 密钥或 Cloudflare 账户，支持种子参数复现
- 提供对话、公共声明、程序修订与建造历史的观察界面

## 适用场景

- 观察多智能体社会的涌现行为与语言形成
- 研究基于 agent 的建模与可编程世界规则机制
- 复现并核查模拟中的事件与程序变更记录

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # CYMONIA · An artificial life simulation where AI agents write code
> L48: The **Sovereign World** engine combines agent-based modeling, local decision-making and sandboxed JavaScript execut

## 星数曲线

```mermaid
xychart-beta
    title "SignalLayerLabs/CYMONIA 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-21 16 → 2026-12-26 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `95e2f3a2c6ea` · [字段定义](../../DATASET.md)*
