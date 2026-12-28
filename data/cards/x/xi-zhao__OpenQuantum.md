# xi-zhao/OpenQuantum

⭐ 75 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**给量子科研者的 AI Agent 工作台：Skill 套件+桌面客户端**

面向量子计算科研人员的 Agent 工作台，以双形态交付：OQ 插件版（Skill 套件+单文件 CLI，接入 Codex/Claude Code/OpenCode 等宿主）与 OpenQuantum Desktop 桌面客户端。内置 194 个 Skill、91 个 MCP 服务连接与 122 个锁定 SDK 环境（Qiskit/PennyLane/QuTiP 等），覆盖算法、纠错、化学、纠错等方向；机制上强调算验分离，用独立复核器与 Lean 形式化核查区分运行完成与科学验收。需 Node.js 24+，科学依赖按需在独立目录准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 194 个内置 Skill 与 91 个 MCP 服务连接，122 个锁定 SDK/源码环境
- 9 个显式顶层开关（/oq-mode、/grill、/literature-check 等），默认零上下文占用
- 算验分离：Scientific Validator、独立数值参考与 Lean 4 机器证明核查
- 双形态：插件版（零常驻进程）与桌面客户端（11 项 L3 可回放验收）

## 适用场景

- 让 AI Agent 调用 Qiskit/PennyLane 等工具跑量子算法并留存可复算依据
- 写论文前用 /literature-check 逐句核对文献与付费墙分桶
- 在本地无量子云账户情况下运行 49 项开源算法示例
- 接入 Codex/Claude Code/OpenCode 宿主共享同一量子科研核心

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L4:  统一双形态交付：OQ 插件版（独立 Skill 套件 + 本地 CLI，适配 Codex / Claude Code / OpenCode）· OpenQuantum Desktop 桌面客户端
> L54: |**OQ 插件版（Skill 套件 + 本地 CLI）**|在 Codex / Claude Code / OpenCode（及标准 Agent Skills 宿主）中追求零默认上下文开销、零常驻进程|Node.js 24+（可
> L295: OpenQuantum 以一份**与宿主解耦的共享科研核心**（能力策略、锁定依赖、Tool/校验器实现与科学合同）支撑两条清晰形态：**OQ 插件版（独立 Skill 套件 + `oq.mjs` CLI）**与 **OpenQ

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-28"]
    y-axis "stars" 73 --> 77
    line [75, 76, 74, 75, 75]
```

2026-11-29 75 → 2026-12-28 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `bb6fd998f2d4` · [字段定义](../../DATASET.md)*
