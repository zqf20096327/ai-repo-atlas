# thenabbu/BharatCode-VSCode-Extension

⭐ 78 · TypeScript · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/thenabbu/BharatCode-VSCode-Extension) · [官网](https://bharatcode.ai) · 个人维护

**接入 bharatcode.ai 的 VS Code 编码 Agent 扩展**

bharatcode.ai（LLM 推理服务商）的 VS Code 客户端扩展，由 Kilo Code（OpenCode 的 fork）再 fork 而来，内置完整 agent 运行时并预配置该服务商的 endpoint 与模型。功能包括跨文件编辑与 diff 审批、Code/Plan/Ask/Debug 四种模式与自定义 agent、基于 git worktree 的并行会话、终端与浏览器执行、MCP/skills/rules 纯文本配置。支持浏览器登录或 API key 两种认证。需 VS Code 1.105.1+，运行时打包在扩展内，模型远程服务需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装即用：provider、endpoint、模型预配置，登录后即可运行
- 四种模式（Code/Plan/Ask/Debug）与自定义 agent 纯文本定义
- Agent Manager 并行会话，各占独立 git worktree
- 支持自定义 provider：OpenAI/Anthropic/OpenAI 兼容端点，自带 key

## 适用场景

- 在 VS Code 中通过对话让 agent 编辑代码并审阅 diff
- 让 agent 执行构建、读取报错并自行修复
- 多个任务并行推进且互不干扰 git 状态
- 接入自有 OpenAI/Anthropic key 使用其他模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **BharatCode for VS Code** installs the whole agent for you — runtime, provider, endpoint and models included. Sign
> L104: **This extension** is the VS Code client for that provider. It ships the agent runtime inside the package and poin
> L110: It is a fork of Kilo Code, itself a fork of OpenCode. Those projects and their contributors built the agent this p

## 星数曲线

```mermaid
xychart-beta
    title "thenabbu/BharatCode-VSCode-Extension 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-30"]
    y-axis "stars" 1 --> 85
    line [13, 19, 27, 30, 38, 8, 50, 77, 78, 78]
```

2026-10-28 13 → 2026-11-30 78（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `41f2fc09e6e5` · [字段定义](../../DATASET.md)*
