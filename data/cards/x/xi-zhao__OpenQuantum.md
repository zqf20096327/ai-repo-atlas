# xi-zhao/OpenQuantum

⭐ 74 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**量子科研 Agent 工作台：让 AI 调用 122 个量子软件环境并核验结果**

OpenQuantum 是一份共享量子科研插件与配套工作台，连接 122 个锁定的量子计算与形式化环境（Qiskit、PennyLane、QuTiP、Stim、Lean 4 等），提供 194 个内置 Skill、91 个 MCP 服务连接与 49 项可执行算法示例。通过 Codex 插件或 Desktop/Web 宿主，用户以自然语言提出量子任务，Agent 调用工具执行计算，并以独立数值参考、Scientific Validator 与 Lean 形式化核查区分'运行完成'与'科学验收'。量子云真机任务默认关闭或只读；加速实测基于固定输入的专项基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 122 个锁定 SDK/源码环境与 49 项可执行算法示例
- 科学验收机制：独立参考、物化结果重读、Lean 4 机器证明核查
- 同一插件支持 Codex 与 Desktop/Web 双宿主，BYOM 不绑定模型厂商
- 11 项 DSH 侧可回放 L3 科学验收能力

## 适用场景

- 用自然语言让 Agent 跑 VQE、HHL 等量子算法并留下可复算依据
- 为电路编译、纠错译码、误差缓解等任务组合多个量子工具
- 接入 IBM Quantum、本源等量子云做只读后端发现
- 量子课堂教学中使用课程库与互动课堂功能

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4:  开源量子科研智能体插件与工作台 · 连接 122 个锁定量子与形式化环境 · 同时支持 Codex 与 Desktop
> L63: OpenQuantum 以一份**共享量子科研插件**连接社区专业软件、论文方法与独立核对机制，让 AI 从研究问题出发，选对方法、跑出真实计算、留下可复算的依据。
> L75:  同一套领域能力同时支持 Codex 插件 与 OpenQuantum Desktop / Web ，不造第二套 Agent Runtime，不绑定模型厂商（BYOM，支持任意 Tool Calling 模型），自有代码 MIT 

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-18"]
    y-axis "stars" 71 --> 77
    line [72, 73, 74, 75, 76, 74, 74]
```

2026-11-19 72 → 2026-12-18 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `30fb05f984bf` · [字段定义](../../DATASET.md)*
