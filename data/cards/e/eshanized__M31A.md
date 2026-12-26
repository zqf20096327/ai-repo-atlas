# eshanized/M31A

⭐ 25 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/eshanized/M31A) · [官网](https://m31a.tonmoyinfrastructure.org/) · 组织维护

**终端里的开源 AI 编码代理：读代码、改代码并复核结果**

以终端为主要界面的 TypeScript 编码代理，在打开的仓库中提供代码解释、依赖追踪、变更规划、文件编辑、命令执行与结果复核。通过工作区信任、审批模式、策略与可选沙箱控制工具执行。内置静态依赖影响分析（M31A Impact，覆盖 TypeScript/JavaScript/JSON/Python），支持多模型提供商路由与自定义 OpenAI 兼容端点、MCP 工具、专用子代理、会话恢复、Telegram 远程控制与 headless JSON 输出。MIT 许可，经 npm、平台二进制包或源码分发。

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

- 静态依赖影响分析：本地依赖图 + 确定性引擎 + 模型解读（--json 输出原始报告）
- 多提供商路由：NVIDIA NIM（默认）、Groq、OpenRouter、TokenRouter、OrcaRouter、Cloudflare Workers AI 及自定义 OpenAI 兼容端点
- 工作区信任、审批模式、策略与容器/OS 级沙箱控制工具执行
- MCP 服务器、原生 LSP 客户端、子代理/实验性代理团队、Telegram 远程控制

## 适用场景

- 在陌生仓库中让 AI 解释认证流程并追踪请求路径
- 修改共享模块前评估变更对依赖方的影响
- 通过 Telegram 远程批准代理的权限请求
- 用 headless JSON 输出把代理嵌入脚本与后台任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: M31A is an open-source coding agent that runs in your terminal and works in the
> L6:  A terminal-based coding agent for understanding repositories, making changes, and checking the work.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `82762cef927c` · [字段定义](../../DATASET.md)*
