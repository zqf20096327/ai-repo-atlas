# muaaz9329/cheap-ag

⭐ 363 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/muaaz9329/cheap-ag) · [官网](https://cheapag.com) · 个人维护

**给 Claude Code/Codex 用户的省钱编码代理：让廉价模型写代码**

以 MCP/插件形式接入 Claude Code 与 Codex 的成本优化工具：让前沿模型负责规划决策，把具体编码委派给每次约半美分的廉价模型（如 DeepSeek），代码在其独立工作副本中完成并通过测试后才落地。提供 provider 切换、Ollama 本地模型、命令拦截与 takeover 策略、git worktree 隔离等机制。安装需 Node.js 20+ 与已有 Claude Code/Codex 环境；Windows 需 Git Bash。作者在 SWE-bench Verified 上做了对比测试并披露了未解决的难题用例。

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

- 前沿模型规划、廉价模型写代码，token 消耗降 55-63%（作者报告的测试数据）
- 支持 7 种 provider 与任意 OpenAI 兼容端点（含 llama.cpp、vLLM、LM Studio）
- Ollama 本地端点无需 API key，数据不离开本机
- git worktree 隔离执行，测试通过才合入

## 适用场景

- $20 订阅计划经常触顶，想用廉价模型承担编码量
- 让学生或预算有限的开发者也能用前沿模型规划工作
- 本地模型写代码、不把代码发到云端

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  For Claude Code and Codex
> L25: Works in Claude Code and Codex. One login covers both.
> L166: **Cheap Agent fixes the org chart.** Your frontier model plans and decides. A model that costs half a cent per tas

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ed6dd70a38c1` · [字段定义](../../DATASET.md)*
