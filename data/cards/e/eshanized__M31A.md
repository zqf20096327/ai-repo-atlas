# eshanized/M31A

⭐ 24 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/eshanized/M31A) · [官网](https://m31a.tonmoyinfrastructure.org/) · 个人维护

**终端里的开源 AI 编码代理：读懂仓库、改代码并自查**

M31A 是一个在终端中运行的开源编码代理，用 TypeScript 编写，MIT 许可。它在用户打开的仓库内工作：解释代码、追踪依赖、规划变更、编辑文件、运行命令并复核结果。内置 M31A Impact 静态依赖影响分析（TypeScript/JavaScript、JSON、Python 分析器），支持工作区信任、审批模式与沙箱控制工具执行；可接入 MCP 服务器、Agent Skills、LSP 语言服务器，通过 Telegram 远程处理权限请求，支持无头 JSON 输出与后台调度。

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

- M31A Impact：本地依赖图 + 确定性报告与 AI 影响评估（--json 原始输出）
- 多提供商路由：NVIDIA NIM（默认）、Groq、OpenRouter 等及自定义 OpenAI 兼容端点
- 工作区信任、审批模式、策略与可选容器/OS 级沙箱控制工具执行
- MCP 服务器、Agent Skills、原生 LSP 客户端与实验性 Chrome Browser Agent

## 适用场景

- 在终端里让代理解释陌生代码库并追踪请求路径
- 改动共享模块前查看静态依赖影响与关联测试
- 通过 Telegram 远程批准代理的权限请求
- 以无头 JSON 模式把代理任务接入脚本与后台调度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A terminal-based coding agent for understanding repositories, making changes, and checking the work.
> L30: M31A is an open-source coding agent that runs in your terminal and works in the
> L36: M31A is written in TypeScript and released under the MIT License. It works with

## 星数曲线

```mermaid
xychart-beta
    title "eshanized/M31A 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21"]
    y-axis "stars" 11 --> 25
    line [12, 15, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-22 12 → 2026-12-21 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `017b4033caa8` · [字段定义](../../DATASET.md)*
