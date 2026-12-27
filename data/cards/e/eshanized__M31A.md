# eshanized/M31A

⭐ 25 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/eshanized/M31A) · [官网](https://m31a.tonmoyinfrastructure.org/) · 组织维护

**终端内开源 AI 编码代理：理解代码库、改代码并自查**

运行于终端的开源编码代理（TypeScript，MIT），在打开的仓库中解释代码、追踪依赖、规划变更、编辑文件、运行命令并审查结果。执行受工作区信任、审批模式、策略与可选沙箱约束。内置静态依赖影响分析（M31A Impact，先确定性引擎后模型解读），支持 MCP 服务器、子代理与实验性代理团队、LSP 接入、会话恢复与 OpenCode 会话延续，可通过 Telegram 远程处理权限请求，并支持 headless JSON 输出与本地调度器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- M31A Impact 静态依赖图分析（支持 TS/JS/JSON/Python）
- 多 provider 路由：NVIDIA NIM（默认）、Groq、OpenRouter 等 8 个内置通道及自定义 OpenAI 兼容端点
- 工作区信任、审批模式、策略与可选容器/OS 级沙箱控制
- MCP 服务器、Agent Skills、hooks、ACP 客户端接入

## 适用场景

- 在终端里让 AI 解释陌生代码库并追踪依赖路径
- 让代理做最小化代码变更并运行相关检查
- 编辑共享模块前评估改动影响范围
- 通过 Telegram 远程审批代理的权限请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  A terminal-based coding agent for understanding repositories, making changes, and checking the work.
> L76: M31A is an open-source coding agent that runs in your terminal and works in the
> L82: M31A is written in TypeScript and released under the MIT License. It works with

## 星数曲线

```mermaid
xychart-beta
    title "eshanized/M31A 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-25", "2026-12-27"]
    y-axis "stars" 11 --> 26
    line [12, 15, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-28 12 → 2026-12-27 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a78045a92da` · [字段定义](../../DATASET.md)*
