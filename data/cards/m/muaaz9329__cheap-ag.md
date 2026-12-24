# muaaz9329/cheap-ag

⭐ 363 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/muaaz9329/cheap-ag) · [官网](https://cheapag.com) · 个人维护

**让 Claude Code/Codex 把写码任务交给廉价模型执行的插件**

以 MCP 服务器/hooks 形式接入 Claude Code 与 Codex 的一次登录工具：前沿模型负责规划与决策，低成本模型在项目副本中执行具体写码，改动需通过测试后才交付。支持 OpenRouter、DeepSeek、Ollama 等多 provider 切换，可配置接管策略、命令白名单、回合上限与清理周期；每个项目需 /cheapag:allow 同意后才发送代码。运行需 Claude Code 或 Codex 与 Node.js 20+，Windows 需 Git Bash，macOS/Linux/Windows 可运行。作者自述在 SWE-bench Verified 上对比了 token 消耗，并给出最难题解出率略低的说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前沿模型规划、廉价模型执行的双层分工，改动须测试通过
- 7 个 provider 一键登录与 /cheapag:provider 切换
- Ollama 本机端点支持零外发、零密钥的本地运行
- cheapag.json 可配置接管模式、命令白名单与回合上限

## 适用场景

- 用 $20 的 Claude 订阅完成更多编码任务、减少 Opus token 消耗
- 在无 API key 的本地模型上运行编码 agent
- 多 provider 间按成本切换廉价模型执行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  For Claude Code and Codex
> L25: Works in Claude Code and Codex. One login covers both.
> L95: |#|Provider|Get a key|Good to know|

## 星数曲线

```mermaid
xychart-beta
    title "muaaz9329/cheap-ag 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 338 --> 365
    line [342, 345, 346, 348, 340, 342, 344, 346, 347, 348, 349, 351, 353, 355, 356, 357, 359, 363]
```

2026-11-25 342 → 2026-12-24 363（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a798b074ed73` · [字段定义](../../DATASET.md)*
