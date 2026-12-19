# xi-zhao/OpenQuantum

⭐ 74 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**给量子科研人员的 AI Agent 工作台：调用锁定环境跑可核对的量子计算**

OpenQuantum 将量子科研软件栈（Qiskit、PennyLane、QuTiP、Stim 等 122 个锁定环境）封装为 194 个 Skill 与 91 个 MCP 服务连接，供 AI Agent 通过 Tool Calling 调用执行量子算法、仿真与纠错任务，并以独立数值参考、Scientific Validator 与 Lean 4 机器证明等机制区分「运行完成」与「科学验收」。交付双形态：可接入 Codex/Claude Code/Cursor 等宿主的纯 Skill 套件与零依赖 CLI，以及 Desktop/Web 科研工作台。支持 IBM Quantum、IonQ 及多家国内量子云只读发现，真机任务默认关闭、按需显式开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 122 个锁定 SDK 环境与 49 项可执行算法示例（QFT、VQE、HHL、QAOA 等）
- 四层核对机制：独立数值参考、物化结果重读、Scientific Validator、Lean 4 机器证明
- 11 项可回放 L3 科学验收能力
- 本地数值计算零密钥可用，量子云凭据默认只读发现

## 适用场景

- 让 AI Agent 直接调用 Qiskit/PennyLane 跑 VQE、HHL 等算法并核对结果
- 量子纠错与误差缓解的仿真与独立验证
- 接入 IBM Quantum 等云后端做只读硬件发现
- 以 Skill 套件形式在 Codex/Claude Code/Cursor 中执行量子任务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L63: OpenQuantum 以一份**共享量子科研插件**连接社区专业软件、论文方法与独立核对机制，让 AI 从研究问题出发，选对方法、跑出真实计算、留下可复算的依据。
> L75:  同一份量子科研核心同时交付为 独立纯 Skill 套件与 CLI （6 个显式 Skill + 零依赖 <code>oq.mjs</code>，适配 Codex / Claude Code / OpenCode / Antigr
> L132: 当前源码分发 **194 个内置 Skill、91 个 MCP 服务连接、5 个原生量子 Tool**，并为 **122 个 SDK/源码环境**提供原生 API 使用路径（其中 **11 项能力**已接入 DSH 侧可回放 L

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-19"]
    y-axis "stars" 71 --> 77
    line [72, 73, 74, 75, 76, 74, 74]
```

2026-11-20 72 → 2026-12-19 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb39472f8846` · [字段定义](../../DATASET.md)*
