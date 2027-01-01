# eshanized/M31A

⭐ 25 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/eshanized/M31A) · [官网](https://m31a.tonmoyinfrastructure.org/) · 组织维护

**终端内的开源 AI 编码 agent，理解代码库并执行修改**

在终端中运行的 TypeScript 编码 agent，打开仓库后可解释代码、追踪依赖、规划变更、编辑文件、运行命令并复核结果。通过工作区信任、审批模式、策略与可选沙箱控制工具执行。内置多提供商路由（NVIDIA NIM 默认）与自定义 OpenAI 兼容端点，支持 MCP 服务器、Agent Skills、ACP 客户端、Telegram 远程控制与无头 JSON 输出。M31A Impact 提供静态依赖图与影响分析（当前覆盖 TS/JS、JSON、Python）。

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

- M31A Impact 本地静态依赖图与影响分析，支持 --json 确定性报告
- 内置 NVIDIA NIM/Groq/OpenRouter 等多个提供商与自定义 OpenAI 兼容端点
- 子 agent 委派与实验性 agent 团队（Git worktree 隔离）
- Telegram 远程网关、无头 JSON 运行与本地调度器

## 适用场景

- 让 agent 解释陌生代码库并追踪模块依赖路径
- 用自然语言发起小规模代码修改并跑相关检查
- 编辑共享模块前评估变更影响范围
- 通过 Telegram 远程审批本地运行中的任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L76: M31A is an open-source coding agent that runs in your terminal and works in the
> L82: M31A is written in TypeScript and released under the MIT License. It works with
> L112: - **A model provider account:** M31A uses NVIDIA NIM by default. You can use

## 星数曲线

```mermaid
xychart-beta
    title "eshanized/M31A 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-25", "2027-01-01"]
    y-axis "stars" 11 --> 26
    line [12, 15, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-02 12 → 2027-01-01 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `066ff6cf5be1` · [字段定义](../../DATASET.md)*
