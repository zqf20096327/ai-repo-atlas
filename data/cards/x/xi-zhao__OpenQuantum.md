# xi-zhao/OpenQuantum

⭐ 75 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**量子科研 Agent 工作台：让 AI 调用量子软件栈并留下可复算依据**

面向量子科研的开源 Agent 工作区，同一核心以两种形态交付：OQ 插件版（194 个内置 Skill、202 项能力目录与零依赖 oq.mjs CLI，接入 Codex/Claude Code/OpenCode 宿主）与 OpenQuantum Desktop 桌面客户端。整合 Qiskit、PennyLane、QuTiP 等 122 个锁定 SDK 环境与 91 个 MCP 服务连接，提供 49 项可执行算法示例；通过算验分离、独立复核器与 L3 可回放验收区分运行完成与科学验收。提供 macOS Apple Silicon DMG，其他平台可源码启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 194 个内置 Skill、91 个 MCP 服务连接与 5 个原生量子 Tool，整合 122 个锁定 SDK 环境
- 9 颗显式开关 Skill（文献验真、审稿模拟、Lean 4 形式化核查等）与零依赖 CLI
- 算验分离机制：Scientific Validator 独立检查与 11 项 L3 可回放科学验收
- 本地数值后端无需量子云账户；IBM Quantum、IonQ 等云后端默认只读、按需开启

## 适用场景

- 让 AI Agent 直接调用 Qiskit/PennyLane 等运行量子算法示例并核对结果
- 写论文前用 /literature-check 验真引言文献并逐句核对公开全文
- 量子纠错、误差缓解等方向的仿真与独立复核
- 通过只读发现查询国内外量子云后端拓扑与校准信息

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  OpenQuantum — 共建可信的量子科研智能
> L46:  完整源码仓库声明 202 项能力 （含 194 个内置 Skill 、 91 个 MCP 服务连接 、 5 个原生量子 Tool 与 122 套锁定 SDK 环境 ，其中 DSH 侧接通 11 项 L3 可回放验收 ）；独立 C
> L183: OpenQuantum 以一份**共享量子科研插件**连接社区专业软件、论文方法与独立核对机制，让 AI 从研究问题出发，选对方法、跑出真实计算、留下可复算的依据。

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-27"]
    y-axis "stars" 73 --> 77
    line [75, 76, 74, 75, 75]
```

2026-11-28 75 → 2026-12-27 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a6f8d34d8731` · [字段定义](../../DATASET.md)*
