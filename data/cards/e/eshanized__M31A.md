# eshanized/M31A

⭐ 25 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/eshanized/M31A) · [官网](https://m31a.tonmoyinfrastructure.org/) · 个人维护

**给开发者的终端编码 agent：理解仓库、改代码并复核**

运行在终端的开源编码 agent，在打开的仓库中解释代码、追踪依赖、规划变更、编辑文件、执行命令并审查结果。执行受工作区信任、审批模式、策略与可选沙箱约束。内置静态依赖影响分析（M31A Impact，覆盖 TS/JS、JSON、Python），支持多 provider 路由（NVIDIA NIM 默认，另有 Groq、OpenRouter 等 8 种内置及自定义 OpenAI 兼容端点）、MCP 工具、LSP 客户端、子代理、Telegram 远程控制与无头 JSON 输出。MIT 许可，TypeScript 编写。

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

- 静态依赖影响分析 /impact：确定性引擎加模型解读，输出 JSON 报告
- 多 provider 路由：NVIDIA NIM 默认，Groq/OpenRouter/Cloudflare Workers AI 等 8 个内置及自定义 OpenAI 兼容端点
- 会话恢复、检查点回退，可发现并延续 OpenCode 会话
- MCP、Agent Skills、hooks、ACP 客户端接入与 Telegram 远程审批

## 适用场景

- 让 agent 解释陌生代码库并追踪请求路径
- 在共享模块或导出符号变更前评估影响范围
- 审批模式下让 agent 做最小修改并运行相关测试
- 通过 Telegram 远程处理权限请求与后台任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: M31A is an open-source coding agent that runs in your terminal and works in the
> L37: M31A is written in TypeScript and released under the MIT License. It works with
> L67: - **A model provider account:** M31A uses NVIDIA NIM by default. You can use

## 星数曲线

```mermaid
xychart-beta
    title "eshanized/M31A 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 26
    line [12, 15, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-27 12 → 2026-12-26 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `701c6fb290eb` · [字段定义](../../DATASET.md)*
