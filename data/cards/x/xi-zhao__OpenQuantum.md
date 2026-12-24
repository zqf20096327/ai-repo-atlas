# xi-zhao/OpenQuantum

⭐ 75 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xi-zhao/OpenQuantum) · [官网](https://xi-zhao.github.io/OpenQuantum/) · 个人维护 · 中文 README

**量子科研 Agent 工作区：插件套件+桌面客户端，让 AI 跑量子计算并留下可复核依据**

同一科研核心以两种形态交付：OQ 插件版（194 个内置 Skill + 零依赖 oq.mjs CLI，接入 Codex / Claude Code / OpenCode 等宿主）与 OpenQuantum Desktop 桌面客户端/Web 工作台。整合 Qiskit、PennyLane、QuTiP、Stim 等 122 套锁定 SDK 环境、91 个 MCP 服务连接与 49 项可执行算法示例，按需在独立目录准备依赖，不触碰原 Conda 环境。机制上强调算验分离：独立数值参考、Scientific Validator 检查与 Lean 4 机器证明核查；本地数值计算无需云凭据，量子云真机默认只读发现、按需开启。桌面安装包目前仅 macOS Apple Silicon DMG，采用 ad-hoc 本地签名，尚无 Developer ID 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 194 个内置 Skill、91 个 MCP 连接、122 套锁定 SDK 环境的量子科研能力目录
- 算验分离：独立闭式解复核、Scientific Validator 与 Lean 4 机器证明核查
- 插件版平时 0 KB 上下文占用，6 颗显式顶层开关按需唤醒
- 支持 IBM Quantum / IonQ / 本源 / 夸父 / 天衍等云后端只读发现与按需真机任务

## 适用场景

- 在 Claude Code / Codex 中直接调用量子算法示例（HHL、VQE、QAOA）
- 写论文时用 /literature-check 逐句核对引言中的文献出处
- 给量子模拟与优化结果跑独立数值复核再采纳
- 从本地或量子云后端查询设备拓扑与校准信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4:  统一双形态交付：OQ 插件版（独立 Skill 套件 + 本地 CLI，适配 Codex / Claude Code / OpenCode）· OpenQuantum Desktop 桌面客户端
> L180: OpenQuantum 以一份**共享量子科研插件**连接社区专业软件、论文方法与独立核对机制，让 AI 从研究问题出发，选对方法、跑出真实计算、留下可复算的依据。
> L292: OpenQuantum 以一份**与宿主解耦的共享科研核心**（能力策略、锁定依赖、Tool/校验器实现与科学合同）支撑两条清晰形态：**OQ 插件版（独立 Skill 套件 + `oq.mjs` CLI）**与 **OpenQ

## 星数曲线

```mermaid
xychart-beta
    title "xi-zhao/OpenQuantum 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 74, 75, 75]
```

2026-11-25 74 → 2026-12-24 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `faa58942d4b0` · [字段定义](../../DATASET.md)*
