# agentlas-ai/Agentlas-OS

⭐ 1,410 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/agentlas-ai/Agentlas-OS) · [官网](https://agentlas.cloud) · 组织维护

**让开发者在常用编程助手中构建、共享与调度 AI agent 包**

一套运行在本机的 agent 构建与编排系统：通过三条命令（build/cloud/network）把对话或需求打包成符合 package-contract.json 契约的 agent 包，由契约 scaffold 与 verify 机制检查缺失项；包可在 Claude Code、Codex、Cursor 等 MCP host 中运行。模型由用户已有助手提供，本机引擎不运行模型；记忆保存在本地 SQLite，可用桌面端与手机 App 管理 agent。需要 Python 3、curl、tar，macOS/Linux 已验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条命令构建/上传/调度 agent 包，契约校验由本地引擎完成
- 同一 agent 包可在 Claude Code、Codex、Cursor 等 MCP host 运行
- 本地 SQLite 记忆（全文检索加小型本地嵌入）
- 提供桌面应用（macOS/Windows/Linux）与手机 App，手机端内置离线运行的小型 AI

## 适用场景

- 把调好的提示词固化成可安装、可分享的 agent 包
- 在多个编程助手之间复用同一套 agent 配置
- 通过 Hub 查找并调用社区公开的 agent

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Build, share, and staff AI agents from the coding assistant you already use.
> L130: - **Your model writes, the engine checks.** The engine never runs a model. Your
> L133: - **One package format.** `package-contract.json` defines the files every

## 星数曲线

```mermaid
xychart-beta
    title "agentlas-ai/Agentlas-OS 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1382 --> 1600
    line [1582, 1445, 1452, 1453, 1455, 1456, 1458, 1459, 1460, 1408, 1400, 1401, 1403, 1404, 1405, 1407, 1409, 1408, 1410, 1412, 1413, 1410]
```

2026-11-07 1,582 → 2026-12-07 1,410（-172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a5f9488a7d69` · [字段定义](../../DATASET.md)*
