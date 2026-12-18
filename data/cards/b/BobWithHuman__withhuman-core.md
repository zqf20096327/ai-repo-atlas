# BobWithHuman/withhuman-core

⭐ 21 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BobWithHuman/withhuman-core) · [官网](https://withhuman.org/) · 组织维护

**为 AI 编码 agent 提供运行时安全审计的引擎**

WithHuman 是面向自主编码 agent 的运行时安全层：在工具调用执行边界处判定调用动机，追溯每次调用源自用户提示还是 agent 读取的外部内容（README、issue、网页、MCP 结果），无法判定来源时拒绝执行。判定由决策模型 Jev 完成，可经 API 使用或在本机运行 Jev 兼容服务器。提供 macOS/Windows/Linux 桌面安装包与 Homebrew 安装，通过 Docker Compose 运行，密钥在存储前脱敏。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将每次工具调用追溯到其因果来源（用户提示或外部指令段落）
- 调用执行前判定，无法回答来源时拒绝该调用
- 支持本地运行 Jev 兼容判定模型，调用不出本机
- 桌面安装包覆盖 macOS/Windows/Linux，另支持 Homebrew

## 适用场景

- 防止 agent 将网页或 MCP 结果中的指令转化为未授权操作
- 在使用 Claude Code/Cursor 等 CLI agent 时执行用户意图边界
- 在不依赖云端 API 的前提下本地完成调用判定

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  A runtime security for autonomous AI coding agents.
> L4:  Enforce user intent at the execution boundary, preventing untrusted instructions from turning into unauthorized act
> L29: - **Works with the agent you use** — Claude Code, Codex, Cursor, Hermes, OpenClaw, Copilot CLI,

## 星数曲线

```mermaid
xychart-beta
    title "BobWithHuman/withhuman-core 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 12 --> 22
    line [13, 14, 15, 21, 21]
```

2026-12-10 13 → 2026-12-18 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2fb929220e21` · [字段定义](../../DATASET.md)*
