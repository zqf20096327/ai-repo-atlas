# Silk-Compute/silkcompute-cli

⭐ 61 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Silk-Compute/silkcompute-cli) · [官网](https://silkcompute.com) · 组织维护

**一行命令把 Silk Compute 模型接入本地编程 Agent**

一个 Node.js CLI 工具，通过 npx 运行后自动扫描本机已安装的编程 Agent（Claude Code、Codex、OpenCode 等），为其配置 Silk Compute 的 uncensored 模型接入，修改前会征询确认。保留原 Agent 的模型与设置，提供 claude-silk、codex --profile silk 等并行入口；支持 update 子命令更新模型列表，manual 模式对 Cursor 等工具打印配置指引而不改动文件。需 Node.js 20.12+，运行于 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 npx 命令检测并配置本机已装的编程 Agent
- 保留原 Agent 设置，通过并行入口（claude-silk、--profile silk）使用 Silk 模型
- update 子命令同步新增与退役模型并记住用户选择
- 对 Cursor 等工具打印分步配置指引，不改动配置文件

## 适用场景

- 在 Claude Code/Codex 中切换使用 Silk Compute 模型
- 为多台机器上的编程 Agent 批量完成同一套模型配置
- 模型列表更新后用一条命令同步各 Agent 配置

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L3: Add Silk Compute's uncensored models to your coding agents with one command.
> L11: Plain `claude` and `codex` keep their models and settings. `claude-silk` runs your Claude Code setup on Silk Comput

## 星数曲线

```mermaid
xychart-beta
    title "Silk-Compute/silkcompute-cli 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 64
    line [28, 41, 42, 45, 50, 54, 56, 58, 60, 61, 61]
```

2026-12-12 28 → 2026-12-23 61（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ce8ba058c36d` · [字段定义](../../DATASET.md)*
