# xi-zhao/OpenQuantum

⭐ 75 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**给量子科研者的 AI Agent 工作台：接 Qiskit 等工具并做科学验收**

以共享量子科研插件形式连接社区量子软件与论文方法，提供两种交付形态：可装入 Codex/Claude Code/OpenCode/Antigravity/Cursor 的纯 Skill 套件与零依赖 CLI（oq.mjs），以及 DeepSeek Harness Desktop/Web 完整科研工作台。内置 194 个 Skill、91 个 MCP 服务连接、122 个锁定 SDK 环境（Python/Julia/Native/Lean），区分 Tool 执行完成与科学验收，支持独立数值参考与 Lean 4 机器证明核查。MIT 许可，桌面安装包目前仅支持 macOS Apple Silicon。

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

- 194 内置 Skill 与 91 个 MCP 服务连接，122 个锁定 SDK 环境
- 算验分离：Run ≠ Verified，含独立复核器与 L3 可回放科学验收
- 纯 Skill 套件默认上下文零占用，6 颗显式开关按需展开
- 接入 IBM Quantum、IonQ 及多家量子云的只读后端发现

## 适用场景

- 让 AI 助手调用 Qiskit/PennyLane/QuTiP 等工具完成量子计算任务
- 写论文时核查文献真实性与公开全文的限定前提
- 对量子计算结果做独立数值复核与机器证明核查
- 在本地工作台免密接入 Ollama 做离线量子科研闭环

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L118:  同一份量子科研核心同时交付为 独立纯 Skill 套件与 CLI （6 个显式 Skill + 零依赖 <code>oq.mjs</code>，适配 Codex / Claude Code / OpenCode / Antig
> L175: 当前源码分发 **194 个内置 Skill、91 个 MCP 服务连接、5 个原生量子 Tool**，并为 **122 个 SDK/源码环境**提供原生 API 使用路径（其中 **11 项能力**已接入 DSH 侧可回放 L

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 74, 75, 75]
```

2026-11-24 74 → 2026-12-23 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eb0236d3f713` · [字段定义](../../DATASET.md)*
